# libsmb2 changes used in Sangraha

Sangraha links libsmb2 7.0.0 (LGPL 2.1), https://github.com/sahlberg/libsmb2, with the changes in
`libsmb2-7.0.0-sangraha.patch` (2026-12-29, `lib/sync.c` only). The patch is under the same license, LGPL 2.1.

1. When the connection drops while a directory is being read, every queued request is completed before its
   memory is freed. (Upstream fixed the same problem after 7.0.0 in commit 1dc79e316.)
2. When a reply stops arriving part-way, the wait ends after the timeout instead of never ending.

To get the modified source:

```
git clone --depth 1 --branch libsmb2-7.0.0 https://github.com/sahlberg/libsmb2.git
cd libsmb2
git apply ../libsmb2-7.0.0-sangraha.patch
```

CMake options used: `BUILD_SHARED_LIBS=OFF`, `ENABLE_EXAMPLES=OFF`, `ENABLE_GSSAPI=OFF`, `ENABLE_LIBKRB5=OFF`,
`ENABLE_LIBQUIC=OFF`, `ENABLE_RDMA=OFF`, `ENABLE_UTILS=OFF`, `CMAKE_BUILD_TYPE=Release`.
