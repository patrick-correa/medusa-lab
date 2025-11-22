# Medusa Lab (Desafio DIO)

Objetivo: Colocar em prática conceitos aprendidos no Bootcamp Cybersegurança 2025 utilizando ambiente controlado para testes de ataque de força-bruta com Kali Linux e Medusa contra máquinas virtuais vulneráveis. Aqui será utilizado o protocolo FTP, que é antigo e envia credenciais em texto puro (sem criptografia) por isso é ótimo para exercícios de pentest.

## Aviso Legal
Testes realizados apenas na VM de laboratório Metasploitable 2, nenhum sistema real foi utilizado nesta atividade.

**Não execute ataques em redes/serviços sem autorização.**

## Passos seguidos
1. Configuração do ambiente.
2. Criação de wordlists.
3. Usar `medusa` para ataques de força-bruta.

## 1. Configuração do ambiente

### Máquinas virtuais no VirtualBox

- `Kali Linux` utilizado como atacante. O sistema operacional é um canivete suíço para segurança ofensiva, oferecendo diversas ferramentas prontas.
- `Metasploitable 2` usado como alvo. Uma máquina virtual de laboratório criada com vulnerabilidades propositais para que estudantes de cybersec treinem suas habilidades.

### Configuração da rede
Rede configurada com uma rede interna Host-Only, isolando máquinas virtuais em um ambiente controlado (Para evitar que máquinas vulneráveis tenham acesso à internet).

## 2. Criação de wordlists

### Utilizando o terminal para criar wordlists com as credenciais simples para fins de demonstração

    echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
    echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt

Estes comandos criam duas wordlists: Uma de nomes de usuário e uma com senhas. Ambas simples para demonstração neste lab (uma wordlist real pode ter milhares de credenciais, e a ideia desse lab é apenas exercitar).

## 3. Usando medusa para ataques de força-bruta

### Força bruta com wordlists

    medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6

Este comando tem os parâmetros:

- **-h 192.168.56.102:** Este parâmetro se refere ao endereço do host alvo (-h = host, seguido do endereço IP).  
- **-U users.txt:** Indica a wordlist com nomes de usuário. Se for utilizada "-u" com letra minúscula, o Medusa irá executar o modo Single-user, ou seja, vai testar um usuário específico. Queremos utilizar a wordlist inteira, então usamos o modo Multi-user, para testar linha por linha do arquivo.
- **-P pass.txt:** Define a wordlist de senhas. Assim como em -U, a versão maiúscula indica arquivo com várias entradas, enquanto -p define apenas uma senha específica.
- **-M ftp:** Indica o serviço a ser utilizado no ataque.
- **-t:** Quantidade de threads usadas durante o ataque. Threads são a quantidade de ataques paralelos ao protocolo. Quanto maior o valor, maior a carga no atacante e no alvo (podendo causar travamento)

### Conexão com o servidor FTP após descobrir a senha

Após executar o ataque do passo anterior, a Medusa tem uma saída com todas as tentativas, sejam elas com ou sem sucesso. Com as credenciais em mãos, já podemos conectar no alvo.

Para isso, vamos solicitar uma conexão FTP no Metasploitable 2:

    ftp 192.168.56.102

Após executar essa solicitação, teremos uma saída que vai pedir nome de usuário e senha (nesse caso, msfadmin para ambos):

    Connected to 192.168.56.102.
    220 (vsFTPd 2.3.4)
    Name (192.168.56.102:kali): msfadmin
    331 Please specify the password.
    Password:

Após entrar as credenciais corretas, teremos acesso ao servidor FTP:

    230 Login successful.
    Remote system type is UNIX.
    Using binary mode to transfer files.
    ftp>

## Conclusão

Este foi o meu primeiro laboratório dentro deste universo de Cybersegurança. Com ele eu aprendi muitas coisas novas, como configurar máquinas virtuais de maneira apropriada e também a importância de configurar uma rede interna somente com as máquinas do laboratório para evitar qualquer acidente com uma máquina real na minha rede.

Após a conclusão deste lab, eu percebi como é importante configurar qualquer tipo de dispositivo corretamente, pois a partir de uma senha fraca, um protocolo inseguro ou versão desatualizada de um sistema, um atacante mal-intencionado pode acessar o sistema e roubar dados ou prejudicar serviços essenciais (sistemas críticos, como a rede de uma clínica, por exemplo).

## Próximos passos

Como este foi o meu primeiro contato com esse tipo de exercício, fiquei limitado ao que vi na aula. Mas minha ideia é evoluir este projeto, dando continuidade a partir do acesso FTP que aprendi neste lab. Nos próximos passos quero executar comandos na VM alvo, ler os dados armazenados nela e criar uma backdoor.

Este lab vai servir como um "roadmap" dos meus conhecimentos, onde cada novo commit vai significar que eu aprendi algo novo e evoluí nesse universo incrível da Cybersegurança.

