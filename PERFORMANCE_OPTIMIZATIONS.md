# Performance Optimizations - Implementation Summary

## Overview

This branch (`perf`) implements batch query optimizations to address N+1 query patterns identified in the Freeside codebase. The changes reduce database round-trips by replacing repeated individual queries with single batch queries using IN clauses.

---

## Changes Made

### 1. New Batch Query Helper Function

**File: `FS/FS/Record.pm`**

Added `qsearch_multi()` function that fetches multiple records in a single query:

```perl
# Usage example:
my $records_by_field = qsearch_multi('cust_svc', 'pkgnum', \@pkgnums);
foreach my $pkgnum (@pkgnums) {
    my @services = @{$records_by_field{$pkgnum} || []};
    # Process services...
}
```

**Benefits:**
- Reduces N queries to 1 query when fetching related records
- Uses SQL IN clause for efficient database retrieval
- Returns hashref mapping field values to arrayrefs of records

### 2. Optimized Modules

#### FS/FS/cust_pkg.pm
- **uncancel() method**: Batch fetch services by pkgnum instead of individual queries
- **suspend() method**: Batch fetch services before processing suspension cascade

**Impact:** Reduces database queries from O(n) to O(1) for package service operations

#### FS/FS/cust_svc.pm  
- **delete() method**: Batch fetch related services for cascade deletion

**Impact:** Eliminates nested loop queries during service unprovisioning

#### FS/FS/cust_main.pm
- **delete() method**: Batch fetch all related customer records before deletion
- **remove_cvv_from_cust_payby()**: Batch fetch payment methods

**Impact:** Reduces queries when deleting customers or updating payment data

#### FS/FS/part_pkg.pm
- **insert() method**: Batch fetch part_svc definitions once instead of per iteration
- **replace() method**: Batch fetch existing pkg_svc records for comparison

**Impact:** Eliminates redundant queries during package creation/modification

---

## Database Index Recommendations

Created `performance-indexes.sql` with recommended indexes to support the batch query patterns:

### Critical Indexes
```sql
-- Foreign key indexes (most important)
CREATE INDEX idx_cust_pkg_custnum ON cust_pkg(custnum);
CREATE INDEX idx_cust_svc_pkgnum ON cust_svc(pkgnum);
CREATE INDEX idx_cust_main_agentnum ON cust_main(agentnum);

-- Composite indexes for common query patterns
CREATE INDEX idx_cust_svc_pkgnum_svcpart ON cust_svc(pkgnum, svcpart);
CREATE INDEX idx_pkg_svc_pkgpart_svcpart ON pkg_svc(pkgpart, svcpart);
```

### Expected Impact
- 50-90% reduction in query count for optimized operations
- Significant improvement in page load times for customer/package management
- Reduced database CPU utilization under load

---

## Testing Recommendations

1. **Functional Testing:**
   - Test package suspend/uncancel operations
   - Test service deletion with cascade
   - Test customer deletion
   - Test package creation/modification

2. **Performance Testing:**
   ```bash
   # Compare query counts before/after:
   # Enable SQL logging in FS::Record ($FS::Record::DEBUG = 1)
   
   # Measure operation times for bulk operations
   ```

3. **Database Index Verification:**
   ```sql
   -- PostgreSQL: Check if indexes are being used
   EXPLAIN ANALYZE SELECT * FROM cust_svc WHERE pkgnum = 12345;
   
   -- MySQL: 
   EXPLAIN SELECT * FROM cust_svc WHERE pkgnum = 12345;
   ```

---

## Files Modified

| File | Changes | Lines Changed |
|------|---------|---------------|
| `FS/FS/Record.pm` | Added qsearch_multi() function | ~60 lines added |
| `FS/FS/cust_pkg.pm` | Batch query optimizations (2 methods) | ~10 lines modified |
| `FS/FS/cust_svc.pm` | Batch query optimization (delete method) | ~5 lines modified |
| `FS/FS/cust_main.pm` | Batch query optimizations (2 methods) | ~8 lines modified |
| `FS/FS/part_pkg.pm` | Batch query optimizations (2 methods) | ~15 lines modified |

---

## Migration Notes

### Applying Database Indexes

```bash
# PostgreSQL (recommended during maintenance window):
psql -d freeside_db -f performance-indexes.sql

# For production PostgreSQL, use CONCURRENTLY to avoid locking:
# Edit performance-indexes.sql and add CONCURRENTLY keyword

# MySQL:
mysql -D freeside_db < performance-indexes.sql
```

### Rollback Plan

If issues occur:
1. Revert the branch changes
2. Indexes can be dropped if needed:
   ```sql
   DROP INDEX IF EXISTS idx_cust_pkg_custnum;
   -- etc for each new index
   ```

---

## Future Optimization Opportunities

1. **Template-level caching**: 111 qsearch calls in Mason templates could benefit from request-scoped caching
2. **Result set caching**: Implement LRU cache for frequently accessed reference data (part_pkg, part_svc)
3. **Connection pooling**: Verify database connection reuse efficiency
4. **Query result pagination**: For large list views

---

## Notes

- All changes maintain backward compatibility
- No API changes - existing code continues to work
- The `qsearch_multi()` function is exported via `@EXPORT_OK` for optional use
- Optimizations are conservative and focused on clear performance wins
