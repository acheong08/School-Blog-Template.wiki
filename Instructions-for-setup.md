Base requirements:
`nginx`
`python3`

Python modules:
Do in command line

`cd /path/to/project/src`

`python3 -m venv venv`

`source venv/bin/activate`

`pip3 install -r requirements.txt`

Configurations:

Edit `src/config.json`

Run `python3 reset.py`

Running: 
In the `src` directory:

`gunicorn --workers 5 --bind unix:./app.sock -m 777 wsgi:app` #Start website

`Ctrl+z` #Suspend as job

`bg` #Resume job in background

`isso -c isso.cfg run` #For commenting system

Configure nginx:
```
server {
    server_name _;

    location / {
	include proxy_params;
	proxy_pass http://unix:/path/to/project/src/app.sock;
    }
    location /isso {
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Script-Name /isso;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://localhost:8001;
    }
}
```
Use `certbot` for HTTPS