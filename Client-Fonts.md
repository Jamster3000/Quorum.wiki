# Client Fonts

Quorum's client uses **`.woff2` (Web Open Font Format 2)** for all fonts instead of the traditional `.ttf` (TrueType Font) format. This choice is made for the following reasons:

- **Performance**: `.woff2` is optimized for web delivery, reducing load times.
- **File Size**: `.woff2` offers a **60-70% reduction in file size** compared to `.ttf`, which improves bandwidth efficiency.

---

## Converting `.ttf` to `.woff2`

If you need to convert a `.ttf` font file to `.woff2`, use the following command:

```
py -m fontTools.ttLib.woff2 compress Outfit.ttf
```

---

### Notes
Replace `Outfit.ttf` with the font name file.

Ensure you have the [fontTools](https://github.com/fonttools/fonttools) Python package installed. Install it using:
```
pip install fontTools
```