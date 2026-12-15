# Assistant IA local avec Docker Compose

Assistant de chat qui tourne entièrement en local, sans clé API ni compte externe.
Le projet utilise deux conteneurs orchestrés par Docker Compose :

- **ollama** : le serveur qui exécute le modèle de langage (`llama3.2:1b`), stocké dans le volume `ollama-data`
- **web** : l'interface de chat en Streamlit (`web/app.py`), qui envoie les questions à Ollama en HTTP

## Lancer le projet

1. Construire et démarrer les services :
   docker compose up -d --build

2. Télécharger le modèle (une seule fois, environ 1,3 Go) :
   docker compose exec ollama ollama pull llama3.2:1b

3. Ouvrir l'interface : http://localhost:8501

## Arrêter

- `docker compose down` : arrête les conteneurs et garde le modèle
- `docker compose down -v` : supprime aussi le volume, donc le modèle

## Auteure

Marie-Christy Monteiro – Bachelor Développeur IA, ECE Paris
