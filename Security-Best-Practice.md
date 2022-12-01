
## ALLOW_ALL_HOST
- Never use this in production without isolated network
- or this happened

![image](https://user-images.githubusercontent.com/49940811/204954765-b17f7f4d-b6c1-429b-b77e-0231a16d1e87.png)

### (Un)Isolated Private Network

- Imagine attacker request `http://supersecretserver.local/nuclear.php` this server is not exposed to internet, but thanks to your effort the attacker able to tunnel with this API 
- Innocent example `https://example.com/api/v3/classification/http://192.168.1.39/img/module_table_top.png`

### Solution
- Specify `ALLOWED_HOST` manually
- Blacklist server using `BLOCKED_HOST`
- Or if you want to use `ALLOW_ALL_HOST` just firewall and isolate your app