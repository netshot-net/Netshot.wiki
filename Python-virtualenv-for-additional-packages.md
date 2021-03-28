This is experimental. Requires Netshot 0.16.2 or later.

```
su - netshot -s /bin/bash
cd /usr/local/netshot
mkdir python && cd python
graalpython -m venv venv
source venv/bin/activate
pip3 install [some package].whl
```

Add the following line to `netshot.conf`:

```
netshot.python.virtualenv = /usr/local/netshot/python/venv
```

In your compliance script, you can import the installed package:

```
import site
import ...
```