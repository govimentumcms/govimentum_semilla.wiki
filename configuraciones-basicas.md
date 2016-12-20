Se debe tener en cuenta que para realizar la instalación en una entorno que la conexión este condicionada por un proxy se deben configurar las siguientes variables

Para un SO UNIX o LINUX 

Exportar la variable proxy 

```
export http_proxy=Direccion_proxy o IP: Puesto 
export https_proxy=Direccion_proxy o IP: Puesto 
```

Configurar proxy en GIT 

```
git config --global http.proxy Direccion_proxy o IP:puerto
git config --global https.proxy  Direccion_proxy o IP:puerto
```

