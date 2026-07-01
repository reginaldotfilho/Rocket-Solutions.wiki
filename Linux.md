# Início

Para este projeto, definimos o domínio/identificação do servidor como **SRV-Rocket**. Essa nomenclatura será utilizada como referência ao ambiente durante a configuração e administração do sistema.

---

#  Instalação e Configuração do Linux Logo

O **Linux Logo** é uma ferramenta simples que exibe informações do sistema e uma representação visual da distribuição Linux durante o login em terminais locais.

## Instalação

Atualize a lista de pacotes e instale o pacote `linuxlogo`:

```bash
apt install linuxlogo
```
# Configuração

Após a instalação, configure a exibição automática das informações do sistema na tela de login editando o arquivo /etc/issue.

Execute o comando abaixo:

```bash
cat issue linuxlogo > issue
```
<p> Observação: Dependendo da distribuição Linux utilizada, pode ser necessário ajustar o comando ou editar manualmente o arquivo /etc/issue para incluir a saída do linuxlogo.

# Resultado
<img width="712" height="483" alt="image" src="https://github.com/user-attachments/assets/79c66f96-6621-4557-b90f-bd256bf1b8e2" />


# Acesso à Internet Linux

### Passo a passo

1.  ```cd /etc```
2. Com ```ls```, procure por ```network```
3. Criar um Backup do diretorio **interfaces** ```cp interfaces interfaces.bkp```
4. Entrar no Nano interfaces (editor de texto de diretorio) e editar para receber internet
```bash
# LAN (Gateway)
allow-hotplug enp0s8
iface enp0s8 inet static
address 192.168.101.10/24
```
5. Após isso de ```CRTL + O``` para Salvar o script, logo após de ```ENTER``` e aperte ```CRTL + x``` para sair do editor de texto.
6. para dar um restart no adaptador ```systemctl restart networking```

# Instalação e Configuração do DNS

1. Para instalarmos o DNS usamos o comando ```apt install dnsmaq```
2. Vá para ```/etc```
3. Use o Comando ``` mv dnsmasq.conf dnsmasq.conf.bkp``` para renomear par backup
4. Agora entre no diretorio do DNS ``` nano dnsmasq.conf```
5. Dentro do Script escreva:

```bash
#LAN
interface=enp0s8
bind-interfaces

#DNS
listen-address=192.168.10.101
server=8.8.8.8
server=8.8.4.4
cache-size=1000
```

6. Para restart use o comando ```systemctl restart dnsmasq```

# Configuração do Firewall
Será necessário fazer uma configuração firewall no servidor Debian para que seja permitido somente os acessos de serviços necessários.

<br>

Portas utilizadas
| Protocolo | Porta | Serviço |
|---|---|---|
| ICMP | - | Ping |
| TCP | 22 | SSH |
| TCP/UDP | 53 | DNS |
| TCP | 80 | HTTP |
| TCP | 443 | HTTPS |

### Passo a Passo
1. O arquivo de configuração geral de firewall no Debian é nftables.conf
2. Vá para ```/etc```
3. Use o comando ```nano nftables.conf```
4. Dentro do arquivo, escreva:
```bash
#!/usr/sbin/nft -f

flush ruleset

table inet filter {

         chain input {
                  type filter hook input priority filter; # Chain de entrada (pacotes destinados ao próprio servidor)
                  policy drop; # Bloqueia tudo por padrão (segurança máxima)

                  iif lo accept; # Libera tráfego da interface loopback (localhost)
                  ct state established,related accept; # Permite conexões já estabelecidas ou relacionadas

                  iif "enp4s0" ip protocol icmp icmp type echo-request accept; # Permite ping (ICMP echo request) vindo da rede enp4s0
                  iif "enp4s0" tcp dport 22 accept; # Permite SSH (porta 22) na interface enp4s0
                  iif "enp4s0" tcp dport 53 accept; # Permite DNS via TCP (raramente usado, mas válido)
                  iif "enp4s0" udp dport 53 accept; # Permite DNS via UDP (principal protocolo DNS)

                  iif "enp4s0" tcp dport 19999 accept;  # Permite acesso ao Netdata (monitoramento web)
         }

         chain forward {
                  type filter hook forward priority filter; # Chain para tráfego roteado (entre redes/interfaces)
                  policy drop; # Bloqueia encaminhamento por padrão

                  ct state established,related accept; # Permite tráfego já estabelecido (retorno de conexões)

                  iif "enp4s0" oif "enp0s31f6" tcp dport 53 accept; # Permite DNS TCP da LAN para internet
                  iif "enp4s0" oif "enp0s31f6" udp dport 53 accept; # Permite DNS UDP da LAN para internet

                  iif "enp4s0" oif "enp0s31f6" ip protocol tcp tcp dport {80,443} accept; # Permite HTTP e HTTPS (web) da LAN para internet
         }

         chain output {
                  type filter hook output priority filter; # Chain de saída (tráfego gerado pelo próprio servidor)
                  # policy accept (implícito) # Saída liberada por padrão (não bloqueada)
         }
}

table ip nat {
         chain postrouting {
                  type nat hook postrouting priority 100; # NAT aplicado após roteamento
                  policy accept; # Permite processamento normal do NAT

                  oif "enp0s31f6" masquerade # Faz NAT (masquerade) para saída pela interface WAN
         }
}
```

# Blacklist
Após a configuração do Firewall, criaremos a **Blacklist** para realizar o bloqueio de acesso de alguns sites. Para isso:

### Passo a Passo

1. Entre em ```/etc```
2. Entre em ```dnsmasq.d```
3. Crie e edite o arquivo ```nano blacklist.conf```
4. Neste arquivo você definirá os sites que serão bloqueados para o usuário da rede. Exemplo de script:
```bash
# Blacklist
address=/instagram.com/0.0.0.0
address=/netflix.com/0.0.0.0
address=/roblox.com/0.0.0.0
address=/globo.com/0.0.0.0
```
↳ Nessa configuração os domínios foram bloqueados através do DNS.

5. Ainda no blacklist.conf, aplique também o seguinte script:
```bash
domain-needed
conf-file=/etc/dnsmasq.d/blacklist.conf
```
↳ domain-needed impede consultas sem domínio válido.
↳ conf-file carrega o arquivo blacklist.conf no dnsmasq.

6. Salve a alteração e saia
7. Não se esqueça de reiniciar o serviço: ```systemctl restart dnsmasq```

# Netdata
Para instalar o Netdata, que é o gerenciador de recursos do servidor , o processo é bem simples. Basta seguir esse breve passo a passo:

1. Acesse o servidor, dê o comando ```wget https://my-netdata.io/kickstart.sh```
2. Adicione a devida permissão de execução ao script: ```chmod +x kickstart.sh```
3. Execute o script através do comando ```./kickstart.sh```
4. Por segurança, aplique um restart ao netdata: ```systemctl restart netdata ```
5. E pronto. Você pode acessar o netdata através do computador que possuir o acesso através da rede (porta 19999). No nosso caso, concedemos o acesso a porta "enp4s0".

<img width="1200" height="550" alt="Netdata" src="https://github.com/user-attachments/assets/2fa6af04-029f-4e78-968c-e02860adbf9d" />

# Aplicação Java
Agora instalaremos uma aplicação web Java

1. ```apt update```.
2. ```apt install default-jdk```.

**Para que o servidor web Java possa ser hospedado, Precisamos instalar o Apache tomcat. Para isso:** 

3. ```apt install tomcat11 tomcat11-admin tomcat11-examples tomcat-docs```.
4. Verifique o status com ```systemctl status tomcat11```
5. Vamos agora ativár o administrador do Tomcat11. Caminho para entrar no Tomcat11: ```cd /etc/tomcat11```
6. edite o arquivo de usuários  com: ```nano tomcat-users.xml```
7. Edite o username e o password da chave "user" como preferir

**Por último, vamos instalar o banco de dados mysql**

8. ```install gnupg```
9. ```wget https://dev.mysql.com/get/mysql-apt-config_0.8.39-1_all.deb```
10. verifique se o pacote foi instalado com o comando ```ls``` 
11. ```dpkg -i mysql-apt-config_0.8.39-1_all.deb```

Para atualizar o repositório usa o comando: ```apt update```

12. ```apt install mysql-server```. Escolha uma senha de sua preferência para o root (administrador do banco de dados)
13. Executa o script de reforço de segurança. Reforçar a senha e aceitar as sugestões com (y)
14. Crie o usuário para adminstrar o banco de dados 
``` 
```mysql -u root -p```


```create user `dba`@`%` indentified by `sua senha aqui`;```
```flush privileges;```
```
# Wordpress

O Wordpress é uma ferramenta de adminstração e publicar sites sem precisar cria-lo do zero 

Segue o passo a passo para a instalação do Php

1. Instalação do php. ```apt install php phpmyadmin``` (Atenção! [x] na marcação do apache2)
2. ```systemctl restart apache2```
3. ```php -v```. Para acessar o phpmyuadmin(ferramenta para adminstrar o banco de dados via web)
4. ip_do_servidor/phpmyadmin

Agora segue o passo a passo para para instalar a última instalação do Wordpress

5. Acesse o diretório: ```/var/www```
6. ```wget https://wordpress.org/latest.tar.gz```
7. Descompacta o arquivo: ```-xzvf latest.tar.gz```
8. No diretório html exclui tudo (index.html)
9. Para excluir, executa o comando: ```rm index.html``` após a execução do comando (```cd ..``` para voltar no ```/var/www```)

Extrair e sincronizar os arquivos wordpress no diretório html 


10. ```rsync -avP wordress/ /var/www/html```
11. ```cd html```

ATENÇÃO! mudar as permissões de todos os arquivos para aa apache (www-data)

12. ```chown -r www-data:www-data /var/www/html```   
     la -l

Dica: Antes de prosseguir com a instalação, ajusta a memória do php para 256 ou 512m (E-commerce)  

13. ```cd /etc/php 
    cd apache2
    ls
    php.ini
    cp php.ini php ini..bkp
    nano php.ini
    (procurar memory_limit e alterar de 128m para 512M)
    memory_limit = 512M```

Salva e reinicia o apache2

No navegador de internet, digitar o ip do servidor   