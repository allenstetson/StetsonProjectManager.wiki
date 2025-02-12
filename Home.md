Welcome to the StetsonProjectManager wiki!


## Notes:

### Structure:
client/
  |
  - __init__.py (from ._api import *)
  - _api (object representing the "thing" in the database; contains "createNew", "fromDatabase", properties for children, name, parent, uuid, etc., update, commit, populateFromDatabase)
  - qt/
    |
    - main.py (if name is main, run main() which is qt app stuff like setWindowTitle and widget.show()
    - models/
       |
       - _item.py
       - _tree.py
    - views/
       |
       - _mainwindow.py
       - treeview.py

server/
  |
  - __init__.py (from ._api import * ; from .service import main)
  - _api.py (object representing the "thing", same as client but also with "fromProtobuf")
  - _read.py (mySql connection pool, assembling a mySql query based on filter, get connection, apply enumerated values, getting specific attribs, fetching)
  - _write.py (pooling, connecting, inserting, updating, createOrUpdate)
  - service/
    |
    - main.py (rabbitMQ, flask app, main() with signal handler which runs the flask and then the listener, app and listener functions which run threaded and have interrupt handling, MQ listener declares a queue with a callback which is also defined for message handling).
    - app/
      |
      - __init__.py (with createApp() for flask, specifying config from_object(Config) and registering blueprint.
      - _models.py (uses the server API to create a class representing the "thing" with methods that use API for data.)
      - _views.py (@blueprint.routes as well as before_request_actions() and after which retrieves headers for response time, and which sets up uuids for the calls)
    - config/
      |
      - config.py (Config obj which is just DEBUG=True)
_base.py (A collection of objects generally useful to both the client and the server API. ex: Filter, Status enum)
exceptions.py

### Database:
 TBD