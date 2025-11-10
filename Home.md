# @nuka9510/http-status-enum - Wiki

* http status enum

---

## Install

```shell
npm i @nuka9510/http-status-enum
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/http-status-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/http-status-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/http-status-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

* js

```js
httpStatusEnum.HttpStatus;
```

* mjs

```js
import { HttpStatus } from "@nuka9510/http-status-enum";
```

* cjs

```js
const httpStatusEnum = require('@nuka9510/http-status-enum');

httpStatusEnum.HttpStatus;
```

---

## [Classes](https://github.com/nuka9510/http-status-enum/wiki/Classes)

* **[HttpStatus](https://github.com/nuka9510/http-status-enum/wiki/Classes#httpstatus)**
  * [Enum constants](https://github.com/nuka9510/http-status-enum/wiki/Classes#enum-constants)
  * [Instance properties](https://github.com/nuka9510/http-status-enum/wiki/Classes#instance-properties)
  * [Static methods](https://github.com/nuka9510/http-status-enum/wiki/Classes#static-methods)
* **[StatusType](https://github.com/nuka9510/http-status-enum/wiki/Classes#statustype)**
  * [Enum constants](https://github.com/nuka9510/http-status-enum/wiki/Classes#enum-constants-1)
  * [Instance properties](https://github.com/nuka9510/http-status-enum/wiki/Classes#instance-properties-1)
  * [Static methods](https://github.com/nuka9510/http-status-enum/wiki/Classes#static-methods-1)

---

## Example

```
┌── data
│  └── case_1.json
├── js
│  └── case_1.mjs
└── view
   └── case_1.html
```

* `data/case_1.json`
```json
{
  "name": "http-status-enum",
  "value": "test_case_1"
}
```

* `js/case_1.mjs`

```js
import { HttpStatus } from "@nuka9510/http-status-enum";

const url = new URL('/example/data/case_1.json', location.origin);

fetch(url).then((res) => {
            /** @type {HttpStatus} */
            const httpStatus = HttpStatus.valueOf(res.status);

            if (httpStatus == HttpStatus.OK) {
              return res.json();
            } else {
              throw new Error(res.status);
            }
          })
          .then((json) => {
            console.debug(json);
          })
          .catch((e) => {
            /** @type {HttpStatus} */
            const httpStatus = HttpStatus.valueOf(parseInt(e.message));

            console.error(httpStatus.value, httpStatus.type.value);
          });
```

* `view/case_1.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
</body>
<script type="importmap">
  {
    "imports": { "@nuka9510/http-status-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/http-status-enum/dist/esm/index.min.mjs" }
  }
</script>
<script src="../js/case_1.mjs" type="module"></script>
</html>
```