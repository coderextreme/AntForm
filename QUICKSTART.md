First:
```
./make.sh all          # downloads GraalVM if needed, builds antform.jar + ./antform
./make.sh native       # builds ./antform for your host
```
Then proceed:
```
./antform
```
If you see a link popup instead of a web browser, copy and paste it into a web browser (CTRL-click may work).
Or... run the Swing version:
```
./make.sh run
```

# binaries for other Linuxes
```
./make.sh native linux-amd64-static
./make.sh native linux-arm64
./make.sh native all-linux
```
