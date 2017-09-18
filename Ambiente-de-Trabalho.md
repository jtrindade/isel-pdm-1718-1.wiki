Na unidade curricular utiliza-se como referência a plataforma **Android**.

Não é estritamente necessário ter um dispositivo físico (telemóvel, tablet), uma vez que existem emuladores disponíveis.
A **versão mínima** de Android utilizável em PDM é a **4.0.3 (Ice Cream Sandwich)**, sendo preferível a utilização de dispositivos com versão **4.4 (KitKat) ou superior**.
 
O ambiente de trabalho pode ser baseado em Windows, Linux ou Mac. Recomenda-se a utilização de máquinas com pelo menos **4 GB de RAM e disco SSD**.

### Ambiente de Desenvolvimento

Confirmar que tem instalado o JDK 8:

    javac -version

Caso o comando falhe ou indique uma versão de Java anterior à 8, deve [descarregar](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) e instalar uma versão mais recente. Veja aqui as [instruções para Ubuntu e Linux Mint](http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa).

Descarregar e instalar a versão actual (2.3.x) de [Android Studio](https://developer.android.com/studio/index.html).
* Recomenda-se que escolha uma directoria de instalação que não contenha caracteres fora da gama básica do ASCII.
* Instalar as opções Android Studio, Android SDK e Android Virtual Device
* Na primeira execução, em "SDK Components Setup" seleccionar também "Android Virtual Device"

Criar um novo projecto Android com uma "Basic Activity". Quando o IDE estiver pronto, ir a **File** > **Settings** > **Plugins** e instalar o plugin **Kotlin** da JetBrains.
