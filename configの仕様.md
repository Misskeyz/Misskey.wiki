```
{
	"themeColor": theme color
	"sessionKey": sessionkey
	"sessionSecret": sessionsecret
	"cookie_pass": cookiepass
	"mongo": {
		"uri": eg: mongodb://localhost/Misskey
		"options": {
			"user": username
			"pass": password
		}
	},
	"redis": {
		"host": eg: localhost
		"port": port
	},
	"port": {
		"web": port
		"api": port
		"streaming": port
		"redis": port
	},
	"publicConfig": {
		"domain": ホスト名 eg: misskey.xyz
		"hostname" domainのエイリアス
		"url": URL eg: https://misskey.xyz
		"apiUrl": API URL eg: https://api.misskey.xyz
	},
	"webappid": WebアプリID
}
```