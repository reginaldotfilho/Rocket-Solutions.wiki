# Início

Implantação e configuração do Windows Server para utilização na infraestrutura da Rocket Solutions.

---

## Configuração Inicial

### Nome do Servidor

1. Abrir o Gerenciador do Servidor.
2. Acessar Servidor Local.
3. Alterar o nome do computador para SRV-Rocket.
4. Reiniciar o servidor para aplicar as alterações.

### Agrupamento NIC

Criado para unificar as duas interfaces de rede do servidor.

1. Abrir o Gerenciador do Servidor.
2. Acessar Servidor Local.
3. Selecionar Agrupamento NIC.
4. Criar um novo agrupamento.
5. Definir o nome RocketNIC.
6. Selecionar as duas interfaces de rede disponíveis.
7. Configurar o modo de balanceamento Hash de Endereço.
8. Aplicar as configurações.

Inserir AQUI a imagem do nome do servidor e agrupamento NIC criado.

---

## Serviço DNS

Abrir o Gerenciador do servidor para a instalação da função Servidor DNS.

### Encaminhadores DNS

1. Abrir o Gerenciador DNS.
2. Selecionar o servidor SRV-Rocket.
3. Abrir as propriedades do servidor.
4. Acessar a guia Encaminhadores.
5. Adicionar o endereço do gateway (`192.168.10.1`) configurado na rede.
6. Desmarcar a opção Usar dicas raiz se nenhum encaminhador estiver disponível.
7. Aplicar as alterações.

### Testes de Conectividade

Foram realizados testes para validar o funcionamento da rede e do serviço DNS.

- Ping para o gateway.
- Teste de resolução DNS.
- Teste de conectividade com a Internet.
- Acesso a páginas web pelo navegador.

Inserir AQUI a imagem dos testes realizados.

---

## Acesso Remoto

Foi realizado o teste de acesso remoto ao servidor Debian utilizando o software PuTTY através do protocolo SSH.

1. Realizar o download do PuTTY.
2. Abrir o programa.
3. Informar o endereço IP do servidor Debian (`192.168.10.1`).
4. Informar o usuário do sistema.
5. Informar o usuário root com comando `su`.
6. Acessar o terminal com privilégios administrativos.

Inserir AQUI a imagem da conexão SSH via PuTTY.