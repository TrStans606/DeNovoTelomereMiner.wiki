If for whatever reason the ghcr.io service goes down you can also use Docker to manually rebuild the image: 

1. Run this build command in terminal (macOS and Linux) or PowerShell (Windows):

```shell
docker buildx build --platform linux/amd64 -t denovo_telomere_miner .
```

2. Activate the Docker image with the command:

```shell
docker run --name de_novos -it denovo_telomere_miner bash
```
3. Run the shell script inside the new container enviroment:

```shell
bash install.sh
```

It's that simple! Now the teloport environment is set up perfectly for running. To copy your data from your host machine to the docker image use this command on your host machine:
```shell
docker cp <any file or directory> de_novos:docker/
```
You can also reverse this transfer:
```shell
docker cp de_novos:docker/<insert file path> <any file or directory> 
```

The image also comes equiped with wget and the NCBI sra-toolkit to easily add data from FTP servers or the Sequence Read Archive (SRA) directly from the container itself.