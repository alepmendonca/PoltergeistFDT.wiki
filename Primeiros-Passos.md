Aqui serão colocadas algumas instruções de uso do sistema.

# Instalação
Para instalar o programa, escolha (de preferência) a última versão lançada, na página `https://github.com/alepmendonca/PoltergeistFDT/releases/`.
* Se você nunca instalou o programa, baixe o arquivo com nome PoltergeistFDT<versão>.zip e descompacte-o na pasta de sua preferência.
* Se você já instalou o programa e surgiu uma versão de correção (p.ex. você tem instalada a 0.2.1 e apareceu a 0.2.2), pode apenas baixar o arquivo PoltergeistFDT.exe, substituindo o arquivo existente na pasta de instalação.
* Se você já instalou o programa e surgiu uma versão de atualização (p.ex. você tem instalada a 0.2.2 e apareceu a 0.3), você deve baixar o arquivo com nome PoltergeistFDT<versão>.zip e descompactá-lo na pasta de instalação, substituindo todos os arquivos de mesmo nome.

# Requisitos de Instalação
É necessário ter o Java instalado na sua máquina, para fazer a instalação.
O PoltergeistFDT precisa de 3 softwares para funcionar plenamente:
* **PostgreSQL versão 12 ou superior**, onde serão guardados os dados das auditorias. Você pode baixar a versão mais nova em `https://www.postgresql.org/download/windows/`. Se estiver em um equipamento da Sefaz, a recomendação é instalar o Postgres disponível na Central de Software (programa instalado em todos os computadores Sefaz), chamada **AUD-PostgreSQL**. Devem ser feitas 3 instalações, conforme a sequência sugerida na Central de Software.
* **AIIM 2003**

# Recomendações de Instalação
* **Software para administração e consultas ao banco de dados PostgreSQL**. O PoltergeistFDT serve para facilitar a criação de AIIMs, mas a análise dos problemas em auditorias deve ser feito por você, com base nas informações coletadas do contribuinte presentes no banco de dados. Eu pessoalmente uso o **DBeaver**, que pode ser instalado diretamente da Microsoft Store ou baixando o zip no site `https://dbeaver.io/download/`.
* **EFD PVA ICMS-IPI**, software do Serpro que processa os arquivos SPED EFD e os transforma em tabelas a serem importadas na base de dados PostgreSQL. O PoltergeistFDT até pode ser usado em conjunto com uma instalação existente no seu computador, mas a recomendação é que, durante a instalação do PoltergeistFDT, você decida que o programa instale uma versão para uso próprio. Isso evita que o "hacking" feito pelo PoltergeistFDT não estrague alguma importação de EFD feita manualmente por você.

# Execução
Para iniciar o programa, execute o arquivo PoltergeistFDT.exe dentro da pasta de instalação (é o que tem o ícone de um fantasma).

# Como saber se há novas versões?
Abra o menu **Ajuda -> Sobre**. Ali aparecerá o nome da versão instalada e as novidades da última versão disponível.
Se houver uma nova versão, haverá um botão específico para baixar a nova versão, encaminhando para a página de download.