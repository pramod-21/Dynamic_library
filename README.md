Modularize Key-Value Store using dlopen()

commands used to create
1.For creating .so file
gcc -shared -fPIC -o libkvstore.so libkvstore.c

Link against the dynamic loading library (libdl.so).
gcc uds_server.c -ldl -o uds_server
