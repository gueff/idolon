# Changelog

**added**
**changed**    
**deprecated**
**removed**  
**fixed**  
**security**

------------------------------------------------------------------------------------------------------------------------

## [Released]

### [1.1.3] - 2026-12-01, https://github.com/gueff/idolon/releases/tag/1.1.2

**fixed**

- Non-canonical cast (boolean) is deprecated, use the (bool) cast instead

---

### [1.1.2] - 2020-02-22, https://github.com/gueff/idolon/releases/tag/1.1.2

to avoid problems with filenames (files may have same name, bad charachters may be included ,etc.) 
they are now seofied before saving to cache. Means: string to lower, trim, chars azAZ09 and ._- only.

---

### [1.1.1] - 2020-01-28, https://github.com/gueff/idolon/releases/tag/1.1.1

bugfix: now script stops after successful delivery of an image

---

### [1.1.0] - 2020-01-17, https://github.com/gueff/idolon/releases/tag/1.1.0

- now it is possible to save calculated / resized images in a different place than the original image
- therefore set $_sCachePath variable via config Param or via Setter.
- if no such $_sCachePath is set, then the calculated images will be saved next to the original image in the same folder

---

### [1.0.2] - 2020-01-17, https://github.com/gueff/idolon/releases/tag/1.0.2

- now it is possible to request an image without x/y params. The image with its original size will be served then.
- Aspect ratio calculating was a little bit buggy; fixed now

---

### [1.0.1] - 2020-04-01, https://github.com/gueff/idolon/releases/tag/1.0.1

- with option for preventing oversizing
- Bugfixes:
  - https://github.com/gueff/idolon/commit/82c864d7ac20202a70a956c91e159da473f4e421#diff-a83a23f9c9497ab7e87119eefe4b3149




