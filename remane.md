# Comandos utiles y muy importantes del día a día

Este archivo documenta los comandos usados que más uso en el día a día

## Objetivo

Documentar para facilitar el uso de comandos

## Comandos usados en GIT

```
git init

git status
git add .
git commit -m "Use official Dailymotion embeds for live channels"
git push origin main --force
git push

git log --oneline => Historial


git log --oneline -10
git reset --hard 22f0202
```

Clonar repo `git clone https://github.com/usuario/repo.git` y `cd repo`.

## Comandos más usados en WSL (Linux) para archivos y carpetas

### ✅ Crear

```
mkdir carpeta                  # crear una carpeta
mkdir -p carpeta/subcarpeta    # crear carpeta y subcarpetas anidadas de una vez
touch archivo.md               # crear un archivo vacío
touch a.txt b.txt c.txt        # crear varios archivos a la vez
```

### 🗑️ Eliminar

```
rm archivo.md                  # eliminar un archivo
rm -i archivo.md               # eliminar preguntando confirmación
rm -r carpeta                  # eliminar carpeta (con contenido)
rm -rf carpeta                 # eliminar carpeta y contenido SIN preguntar (cuidado, no hay papelera)
rmdir carpeta                  # eliminar carpeta solo si está VACÍA
```

⚠️ Ojo: `rm -rf` no manda nada a la papelera, se borra de forma permanente. Úsalo con cuidado, sobre todo con rutas como `/ o ~.`

### 📋 Copiar

```
cp archivo.md destino/                  # copiar archivo a otra carpeta
cp archivo.md copia.md                  # copiar y renombrar
cp -r carpeta destino/                  # copiar carpeta completa (recursivo)
cp -r carpeta destino/ -v               # copiar mostrando el progreso (verbose)
```

### ✂️ Mover / "Pegar" (cortar)

En Linux no existe "pegar" como tal — mover es cortar y pegar en un solo paso:

```
mv archivo.md destino/          # mover archivo (equivale a "cortar y pegar")
mv archivo.md nuevo_nombre.md   # renombrar archivo (mismo comando)
mv carpeta destino/             # mover carpeta completa
mv carpeta nuevo_nombre         # renombrar carpeta
```

### 🔍 Extras útiles que casi siempre acompañan a estos

```
ls                  # listar contenido de la carpeta actual
ls -la               # listar todo, incluyendo ocultos, con detalles
pwd                  # ver en qué carpeta estás parado
cd carpeta           # entrar a una carpeta
cd ..                # subir un nivel
cat archivo.md       # ver contenido de un archivo
tree                 # ver estructura de carpetas (si no lo tienes: sudo apt install tree)
```

### Ejemplo de Copiar y pegar en wsl

Opción 2: Mover la carpeta con cp o mv
`cp -r /mnt/c/Users/Dell/Desktop/n8n ~/dev/`

Mover (elimina el original de Windows)
`mv /mnt/c/Users/Dell/Desktop/n8n ~/dev/`

COPIAR
`sudo cp -r /mnt/c/Users/Dell/Desktop/n8n/mi-tienda ~/dev/apps/n8n/`

BORRAR
`sudo rm -rf ~/dev/apps/n8n/mi-tienda`

RAMDON `openssl rand -hex 24`

### ==========================

## Alias

### ==========================

### eza

```
alias ls='eza --icons'
alias ll='eza -lah --icons'
alias la='eza -a --icons'
alias tree='eza --tree --icons'
```

### Navegación

```
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
```

### Git

```
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m'
alias gp='git push'
alias gl='git log --oneline --graph --decorate'
alias gd='git diff'
alias gco='git checkout'
alias gb='git branch'
```

### Docker

```
alias d='docker'
alias dc='docker compose'
alias dps='docker ps'
alias di='docker images'
```

### Utilidades

```
alias cls='clear'
alias c='clear'
alias h='history'
alias grep='rg'
```

### Abrir navegador

`explorer.exe index-11-labs.html`

### Editar

`nano ~/.zshrc`

`nano rename.md`

Luego `ctrl + o` `Enter` `ctrl + x`

### Guarda y recarga

`source ~/.zshrc`

### Comandos utiles

```
npm init -y
npm install cheerio
npm i puppeteer
```

### IP

`hostname -I`

### Raiz

`cd ~`

## Android Studio

```
emulator -avd Pixel_6 -writable-system -no-snapshot-load
adb root
adb shell settings get global http_proxy
```

Conocer directorios `pwd`

Actualizar sistema `sudo apt update && sudo apt upgrade -y`

## ngrok

```
arielfajardo1991@gmail.com
ngrok config add-authtoken 35NcVpQJj2KAdvq69ZMHQzuIpBs_UjokvFBnVhvnNUKYEjYh
ngrok http http://localhost:3000
```

```
NGROK af2019004@gmail.com
ngrok config add-authtoken 3DSV07RgMAuARuN1Nip7Ji8Swyl_5e8sW64ZbdL3KK5FsphK4
ngrok http http://localhost:5678
```

## Node

```
nvm install 20
nvm use 20
```
F