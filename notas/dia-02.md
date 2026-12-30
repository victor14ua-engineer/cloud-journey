1. repaso de linux 

pwd                      # ¿dónde estoy? (print working directory)
ls /                     # ver lo que hay en la raíz
cd /etc                  # ir a la carpeta de configuraciones
ls                       # listar su contenido
ls -l                    # lista larga: permisos, dueño, tamaño, fecha
ls -la                   # igual, pero también muestra archivos ocultos (empiezan con .)
ls -lh                   # tamaños legibles (K, M, G)
cat /etc/os-release      # ver qué versión de Ubuntu tienes
cd ..                    # subir un nivel (quedas en /)
cd ~                     # volver a tu casa
mkdir -p labs/linux/dia-02       # -p crea todas las carpetas intermedias de una vez
touch servidor.conf notas.txt    # crea archivos vacíos
cp servidor.conf servidor.conf.bak   # copiar (respaldo antes de editar: buena práctica)
mv notas.txt apuntes.txt             # mover también sirve para renombrar
mkdir backups
mv servidor.conf.bak backups/        # mover a otra carpeta
ls -R                                # listar todo, incluidas las subcarpetas
rm apuntes.txt                       # borrar un archivo
rm -r backups                        # borrar una carpeta con su contenido
nano servidor.conf  Ctrl+O y Enter: guardar    Ctrl+X: salir
find ~ -name "*.md"              # todos los archivos .md en tu casa
find /etc -name "*.conf"


2. se valido el comando sudo ss -tulpn 
t tecp
u udp
l listening
p proceso
n numero de pueto a cambio del nombreOO
