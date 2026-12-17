First:
```
./make.sh all          # downloads GraalVM if needed, builds antform.jar + ./antform
./make.sh native       # builds ./antform for your host
```
Then proceed:
```
# other Linuxes
./make.sh native linux-amd64-static
./make.sh native linux-arm64
./make.sh native all-linux
```
