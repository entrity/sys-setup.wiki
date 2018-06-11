## Reference 

- [[https://blog.sourced.tech/post/cuda_ldconfig/]] Great resource

## Quick Start

- `ld --verbose | grep SEARCH_DIR` - view current list of library search paths
- `ldd <executable-path>` - view dependency list (of shared libs) of executable
- `ldconfig` - create links and cache for which versions of `.so` files will be used