
# Docker Multi Arch build and push AL2023
```
#build
docker build -f DockerfileAL2023 -t public.ecr.aws/parikshit/lustre-client:arm64-al2023 --build-arg ARCH=arm64/ .
docker build -f DockerfileAL2023 -t public.ecr.aws/parikshit/lustre-client:amd64-al2023 --build-arg ARCH=amd64/ .

#push
docker push public.ecr.aws/parikshit/lustre-client:arm64-al2023
docker push public.ecr.aws/parikshit/lustre-client:amd64-al2023

#create manifest
docker manifest create public.ecr.aws/parikshit/lustre-client:al2023 \
 --amend public.ecr.aws/parikshit/lustre-client:arm64-al2023 \
 --amend public.ecr.aws/parikshit/lustre-client:amd64-al2023

# push manifest
docker manifest push public.ecr.aws/parikshit/lustre-client:al2023
```



# Docker Multi Arch build and push AL2
```
#build
docker build -f DockerfileAL2 -t public.ecr.aws/parikshit/lustre-client:arm64-al2 --build-arg ARCH=arm64/ .
docker build -f DockerfileAL2 -t public.ecr.aws/parikshit/lustre-client:amd64-al2 --build-arg ARCH=amd64/ .

#push
docker push public.ecr.aws/parikshit/lustre-client:arm64-al2
docker push public.ecr.aws/parikshit/lustre-client:amd64-al2

#create manifest
docker manifest create public.ecr.aws/parikshit/lustre-client:al2 \
 --amend public.ecr.aws/parikshit/lustre-client:arm64-al2 \
 --amend public.ecr.aws/parikshit/lustre-client:amd64-al2

# push manifest
docker manifest push public.ecr.aws/parikshit/lustre-client:al2
```
