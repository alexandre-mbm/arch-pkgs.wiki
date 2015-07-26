# Gerar para instalar

```console
$ cd nomedopacote/
$ makepkg
```
Para instalar a partir do arquivo:
```console
$ sudo pacman -U nomedopacote-versão-release-plataforma.pkg.tar.xz
```

# Gerar para AUR
```console
$ cd nomedopacote/
$ makepkg --source
```
Resultado para upload: `nomedopacote-versão-release-plataforma.src.tar.gz`

# Buscar
```console
$ sudo pacman -Ss chuteparanomedopacote
$ sudo yaourt -Ss chuteparanomedopacote
```

# Instalar
```console
$ sudo yaourt -S nomedopacote
```

# Remover
```console
$ sudo pacman -R nomedopacote
```

# Informações sobre pacote
```console
$ sudo pacman -Qi nomedopacote
```
