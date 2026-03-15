# Análise de Tráfego de Rede: Protocolo ARP com Wireshark 🕵️‍♂️🌐

## Descrição do Projeto
Este projeto faz parte dos meus estudos no curso de **Dispositivos de Rede e Configuração Inicial da Cisco**. O objetivo principal foi observar e analisar o comportamento do protocolo **ARP (Address Resolution Protocol)** em uma rede local, identificando como ocorre o mapeamento entre endereços lógicos (IP) e endereços físicos (MAC).

## Tecnologias e Ferramentas Utilizadas
* **Sistema Operacional:** Kali Linux (via WSL2)
* **Hardware:** Laptop Multilaser (Estudos em hardware limitado)
* **Captura de Pacotes:** Wireshark
* **Scanner de Rede:** Nmap
* **Documentação:** Markdown

## Passo a Passo do Laboratório

### 1. Preparação do Ambiente
Para garantir a execução das ferramentas gráficas no ambiente Windows, utilizei o WSL2 com suporte a GUI. O primeiro passo foi atualizar o repositório e instalar as ferramentas necessárias:

```bash
sudo apt update && sudo apt install wireshark nmap -y

2. Mapeamento da Rede
Utilizei o para identificar os dispositivos ativos na rede e forçar a criação de tráfego ARP:nmap

Bash
sudo nmap -sn ***.**.***.*/20

3. Captura com Wireshark
Iniciei a captura na interface e apliquei o filtro de visualização .eth0arp

Solicitação ARP: Observei o pacote de broadcast () onde o host pergunta quem possui determinado IP.ff:ff:ff:ff:ff:ff

Resposta ARP: Analisei a resposta unicast contendo o endereço MAC do dispositivo de destino.

4. Verificação do Cache ARP
Por fim, validei a tabela de vizinhos (ARP Cache) no terminal para confirmar que o mapeamento foi armazenado com sucesso:

Bash
ip neigh show

Resultados
A análise confirmou que o protocolo ARP é essencial para a comunicação na Camada 2 do modelo OSI. Através do Wireshark, foi possível visualizar o campo EtherType 0x0806, característico do protocolo ARP dentro do quadro Ethernet.

📝 Projeto desenvolvido por [Bruno Garcia]


---

