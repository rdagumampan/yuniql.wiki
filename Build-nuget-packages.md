

```console
cd yuniql-extensibility
dotnet pack -p:packageversion=1.0.0-alpha -c release -o nupkgs
```

```console
cd yuniql-core
dotnet pack -p:packageversion=1.0.0-alpha -c release -o nupkgs
```

```console
cd yuniql-plugins\postgresql\src
dotnet pack -p:packageversion=1.0.0-alpha -c release -o nupkgs
```