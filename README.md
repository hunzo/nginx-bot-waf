# Example

```bash
curl -I http://localhost/.env # ควรโดนตัด (444)
curl -A "sqlmap/1.0" -I http://localhost/ # ควร 403
ab -n 200 -c 50 http://localhost/ # ควรเห็น 429 บางส่วนถ้าทะลุโควต้า
```
