# serveurMoteurZMQ

Serveur ZMQ des moteurs RSAI (tourne sur le Motor-Server, 10.0.1.57).

Les interfaces moteurs (clients) sont dans le dépôt **serveurRSAI_ZMQ**
(`zmq_client_RSAI.py`, MainTrees, oneMotorGui, TiltGui, RosaMotors, DanaMotors...).
Le protocole est partagé : si on change `zmq_server_RSAI.py`, vérifier `zmq_client_RSAI.py`.

## Lancement
    python zmq_server_RSAI.py

## Fichiers
- `zmq_server_RSAI.py` : le serveur (ROUTER-DEALER, workers)
- `moteurRSAIFDB.py` : lecture de la base Firebird RSAI (noms, butées, références)
- `PilMotTango.dll` (+ `OpenModbus.*`) : dialogue avec les racks
- `moteurRSAIFDB_dummy.py`, `dummyPilMotTango_dll.py` : mode test sans matériel

## Configuration (propre à la machine, pas dans git)
`confMoteurRSAIServer.ini` est rempli par le serveur depuis la base RSAI et garde
les références des moteurs. Pour le mode test sur un autre PC :
copier `confMoteurRSAIServer.ini.example` en `confMoteurRSAIServer.ini`.

## Dépendances
pyzmq, PyQt6, qdarkstyle, firebird-driver
