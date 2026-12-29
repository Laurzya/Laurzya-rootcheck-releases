# Laurzya Security (ex Laurzya Scan)

Pare-feu, programmes ouverts sur le réseau, connexions ratées et correctifs (Debian, OpenBSD), recherche de rootkits et de virus, audit de sécurité (Lynis), de la gamme [Laurzya](https://laurzya.com) :
mise à jour de la base, analyse en direct, résultats expliqués simplement, export .txt. Debian, Fedora, FreeBSD et OpenBSD.

Dernière version : **1.5.3** (français, English, español). L'application se met ensuite à jour toute seule.

**Debian / Laurzya Linux**
```
wget https://raw.githubusercontent.com/Laurzya/Laurzya-rootcheck-releases/main/laurzya-rootcheck_latest_amd64.deb
sudo apt install ./laurzya-rootcheck_latest_amd64.deb
```

**Fedora**
```
wget https://raw.githubusercontent.com/Laurzya/Laurzya-rootcheck-releases/main/laurzya-rootcheck-latest.x86_64.rpm
sudo dnf install ./laurzya-rootcheck-latest.x86_64.rpm
```

Moteurs d'analyse : Rootkit Hunter (rkhunter) et ClamAV. © 2026 Laurzya.
