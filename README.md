# Hi there 👋

## I'm Gamerz32 — gamer and all-around tech enthusiast.

### About me

- 💻 New Student Developer
- 🌱 I'm always learning!

### What I'm working on

- Sharing progress and code in this profile's repositories.

### Skills & Tech

- Languages: JavaScript (learning), Python (learning)

### Systèmes d'exploitation — 420-239-AH

Compétences développées dans le cours :

- **Administrer** un système Linux : utilisateurs, groupes et droits d'accès
- **Gérer** les processus et la mémoire : tâches en arrière-plan, mémoire vive et fichier d'échange (swap)
- **Écrire** des scripts shell (Bash) : variables, paramètres, conditions et boucles
- **Manipuler** le système de fichiers : redirection, tubes, filtres et archivage

```bash
# Tâches en arrière-plan : lancer, lister, arrêter
tail -f /dev/null &
jobs
kill %1

# Mémoire : consulter l'état et créer un fichier d'échange (swap)
free -h
sudo dd if=/dev/zero of=/swaprev bs=1M count=64
sudo chmod 600 /swaprev
sudo mkswap /swaprev
sudo swapon /swaprev

# Droits d'accès : vérifier et modifier les permissions d'un fichier
stat -c %a affiche.txt
chmod 644 affiche.txt
ls -l affiche.txt
```

### Featured projects

- Check my repositories for random stuff (If i remind myself to update this).
- [Game-Server-Manager-HA](https://github.com/Gamerz32/Game-Server-Manager-HA) : Game Server Manager App for Home Assistant

### Find me

- LinkedIn: [LinkedIn Profile](https://www.linkedin.com/in/samuelferland73/)
- Discord: Gamerz32#7372
- Twitter/X: [Twitter Profile](https://twitter.com/samuelferland73)

---

Thanks for stopping by — feel free to explore my repos and reach out if you want to collaborate or game together!
