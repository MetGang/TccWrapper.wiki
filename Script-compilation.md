## With automatic storage

```cpp
wrapper.Compile();
```

## With user defined storage

```cpp
auto size = wrapper.GetRequiredBufferSize();

auto buffer = std::make_unique<std::byte[]>(size);

wrapper.CompileToBuffer(buffer);
```