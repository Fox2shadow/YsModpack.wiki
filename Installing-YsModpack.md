# How to install YsModpack?

## Windows users
1. Download and install the jre1.8 (Skip this step if you already have the JDK or jre installed):  
2. Download zip or Clone the git package to your computer:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
3. Run hml-3.2.149.exe and enjoy the game.
***
## Linux users
### Arch / Manjaro Linux
Install jdk and jfx:
```sh
sudo pacman -S jdk8-openjdk
sudo pacman -S java8-openjfx
```
Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```

### Ubuntu Linux
Install jdk:
```sh
sudo apt-get install openjdk-8-jdk
```
Configure environment variables:
```sh
sudo vim ~/.bashrc
```
```sh
export JAVA_HOME=/usr/lib/jdk/jdk1.8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:$PATH
```
Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```

### Deepin Linux
Install jdk:
```sh
sudo apt-get install openjdk-8-jdk
```
Configure environment variables:
```sh
sudo vim ~/.bashrc
```
```sh
export JAVA_HOME=/usr/lib/jdk/jdk1.8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:$PATH
```
Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```
