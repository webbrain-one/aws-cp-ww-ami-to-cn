
</think>

# Inicio Rápido

1. Prepare dos cuentas de AWS, una para Worldwide y otra para China.
2. Cree la AMI en su cuenta de Worldwide siguiendo las instrucciones estándar; una vez hecho, la AMI estará disponible en su cuenta de AWS de Worldwide.
3. Para ejecutar la herramienta con los parámetros específicos. Copiará la AMI desde su cuenta de Worldwide a su cuenta de China.<br>
   La herramienta está basada en el SDK de Python [Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html). Puede instalar las dependencias con el siguiente comando:

   ```bash
   pip install -r requirements.txt
   ```

   La herramienta admite los siguientes parámetros:

   | Name                    | Description                                                                                                                                                                                                                                                                                                           | Date type | Required | Default value               | Example values        |
   |-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|----------|-----------------------------|-----------------------|
   | SRC\_AWS\_PROFILE         | El nombre del perfil de AWS de su cuenta de Worldwide. Puede configurar el nombre del perfil en los archivos ~/.aws/credentials y ~/.aws/config. Si desea hacerlo mediante la línea de comandos de AWS CLI, puede consultar la guía en [aquí](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/configure/index.html#configure). | String    | No       | ww                          | Worldwide             |
   | DST\_AWS\_PROFILE         | El nombre del perfil de AWS de su cuenta de China. Puede configurar el nombre del perfil en los archivos ~/.aws/credentials y ~/.aws/config. Si desea hacerlo mediante la línea de comandos de AWS CLI, puede consultar la guía en [aquí](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/configure/index.html#configure).     | String    | No       | cn                          | china                 |
   | AMI\_ID                  | El ID de la AMI que desea copiar. Se encuentra en su cuenta de Worldwide.                                                                                                                                                                                                                                                 | String    | Sí       |                             | ami-0123456789abcdefg |
   | SRC\_BUCKET\_NAME         | El nombre del bucket de S3 utilizado para almacenar el archivo binario temporal de la AMI en su cuenta de Worldwide. Si el bucket no existe, se utilizará uno temporal.                                                                                                                                                          | String    | No       | my-temp-bucket-*{time-now}* | my-src-bucket         |
   | DST\_BUCKET\_NAME         | El nombre del bucket de S3 utilizado para almacenar el archivo binario temporal de la AMI en su cuenta de China. Si el bucket no existe, se utilizará uno temporal.                                                                                                                                                              | String    | No       | my-temp-bucket-*{time-now}* | my-dst-bucket         |
   | TEMP\_BUCKET\_NAME\_PREFIX | El prefijo del nombre del bucket de S3 utilizado para almacenar los archivos temporales para sus cuentas de AWS de Worldwide y China. El bucket se creará automáticamente y se eliminará después de su uso.                                                                                                                                         | String    | No       | my-temp-bucket-             | ami-copy-temp-        |

   Por ejemplo, puede ejecutar la herramienta con el siguiente comando para copiar la AMI *ami-0123456789abcdefg* desde su cuenta de Worldwide a su cuenta de China:

   ```bash
    AMI_ID=ami-0123456789abcdefg python ami_copy.py
    ```
    Una vez que la herramienta se haya ejecutado con éxito, verá la AMI en su cuenta de China. Los registros similares se imprimirán como se muestra a continuación:

   ```base
   Ejecutando, iniciado el 2023-07-27 16:02:05.
   Bucket my-temp-bucket-1690473726 creado (región ap-southeast-1).
   AMI ami-0123456789abcdefg almacenada en my-temp-bucket-1690473726/ami-0123456789abcdefg.bin en la región ap-southeast-1.
   Objeto my-temp-bucket-1690473726/ami-0123456789abcdefg.bin descargado en /tmp/tmpkxldmshq (eliminación automática más tarde).
   Bucket my-temp-bucket-1690474663 creado (región cn-north-1).
   AMI almacenada /tmp/tmpkxldmshq subida a my-temp-bucket-1690474663/ami-0123456789abcdefg.bin.
   Instantánea snap-0c7e05a710089da04 restaurada para la AMI ami-0132c59633dd28339 en la región cn-north-1.
   Instantánea cifrada snap-0875b74f2f9b59c6e duplicada desde snap-0c7e05a710089da04 en la región cn-north-1.
   AMI ami-0123456789abcdefg restaurada en la región cn-north-1. Nuevo ID de AMI: ami-0e95e9a116aa6f348
   Bucket my-temp-bucket-1690474663 eliminado (región cn-north-1).
   Bucket my-temp-bucket-1690473726 eliminado (región ap-southeast-1).
   Listo, finalizado el 2023-07-27 16:44:26.
   ```

    En este ejemplo, la AMI ami-0e95e9a116aa6f348 en su cuenta de AWS de China está lista para ser utilizada.

>> **Nota:**
>> 
>> Técnicamente, esta herramienta debería admitir la copia de la AMI desde una cuenta de AWS de China a una cuenta de Worldwide; sin embargo, aún no la he probado.
