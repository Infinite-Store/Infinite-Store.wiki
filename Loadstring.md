## Notice

If you have Infinite Yield in your automatic startup folder (`./autoexec/`), we recommend you remove Infinite Yield from the folder and replace the `loadstring` with the Infinite Store `loadstring`. This is because Infinite Store already loads Infinite Yield from within the script.

## Loadstring

```lua
loadstring(game:HttpGetAsync("https://load.epik.ml/store.lua"))()
```
or
```lua
loadstring(game:HttpGetAsync("https://raw.githubusercontent.com/Infinite-Store/Infinite-Store/main/main.lua"))()
```