# Welcome to the webui-api wiki!

## Table of Contents

- [API FIX](https://github.com/Meonako/webui-api/wiki#png-info-api-fix)
- [Examples](https://github.com/Meonako/webui-api/wiki/Example)

## PNG info API fix
1. Navigate to `A1111's Web UI root folder` -> `modules` -> `api` -> `api.py`
2. Go to line: 209 or search for `pnginfoapi`
```python
def pnginfoapi(self, req: PNGInfoRequest)
```
3. Change return value from
    ```python
    return PNGInfoResponse(info=result[1])
    ```
    to

    ```python
    return PNGInfoResponse(info=result[1] or "Value of your choice here") # I recommended "None" or ""
    ```