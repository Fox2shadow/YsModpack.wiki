# How to install YsModpack?
![pic](https://raw.githubusercontent.com/linux-downey/bloc_test/master/picture/Makedown/Makedown.png)
## Windows users
1. Download and install the jre1.8 (Skip this step if you already have the JDK or jre installed):  
2. Download zip or Clone the git package to your computer:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
3. Run `hml-3.2.149.exe` and enjoy the game.
***
## Linux users
### Arch / Manjaro Linux
1. Install jdk and jfx:
```sh
sudo pacman -S jdk8-openjdk
sudo pacman -S java8-openjfx
```
2. Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```
4. Enjoy your game.

### Ubuntu Linux
1. Install jdk:
```sh
sudo apt-get install openjdk-8-jdk
```
2. Configure environment variables:
```sh
sudo vim ~/.bashrc
```
```sh
export JAVA_HOME=/usr/lib/jdk/jdk1.8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:$PATH
```
3. Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```
4. Enjoy your game.

### Deepin Linux
1. Install jdk:
```sh
sudo apt-get install openjdk-8-jdk
```
2. Configure environment variables:
```sh
sudo vim ~/.bashrc
```
```sh
export JAVA_HOME=/usr/lib/jdk/jdk1.8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=.:${JAVA_HOME}/bin:$PATH
```
3. Run the game:
```sh
git clone https://github.com/Yousit/YsModpack.git
```
```sh
cd YsModpack/1.12.2 && java -jar HMCL-3.2.149.jar
```
4. Enjoy your game.
