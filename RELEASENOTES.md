### 0.4.2


* parallel multi-phase crafts no longer abort configure with `"MULLE__FOO__LIBRARY` was not found", since dependency libraries are only resolved during the link phase
* header-only (INTERFACE) libraries now leave ``LIBRARY_COMPILE_TARGET`/`LIBRARY_LINK_TARGET`` empty, so callers can distinguish them and avoid the `target "" is not built by this project` error

### 0.4.1


* parallel multi-phase crafts no longer abort configure with `"MULLE__FOO__LIBRARY` was not found", since dependency libraries are only resolved during the link phase
* header-only (INTERFACE) libraries now leave ``LIBRARY_COMPILE_TARGET`/`LIBRARY_LINK_TARGET`` empty, so callers can distinguish them and avoid the `target "" is not built by this project` error

## 0.4.0



* buffer read-after-seek now succeeds instead of returning EOF/EBADF
* seeking in read-only buffers now matches FILE\* behavior instead of failing with EINVAL
* seek-to-end followed by write no longer reports ENOSPC
* dropped obsolete modes-buffer expected output





* source files now explicitly carry BSD-3-Clause license headers
* API documentation reorganized under asset/dox/api/toc/index.md
* README now links to API summary


### 0.3.4



* **BREAKING** removed unused `FILE *fp` parameter from ``mulle_putchar`` signature
* function now correctly matches the underlying `putchar()` semantics
