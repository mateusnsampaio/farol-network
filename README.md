# Farol

**Painel Web de Visibilidade e Gestão de Rede**

O **Farol** traduz o monitoramento profissional de redes e cibersegurança defensiva para uma interface acessível a microempresas, escolas, clínicas e residências, mantendo a engenharia técnica disponível para profissionais de TI.

> **Acesso à demonstração ao vivo:** [Abrir Plataforma Farol](https://farol-painel.ai.studio/)

---

## Capturas de Tela

### Visão Geral e Índice de Saúde da Rede
![Visão Geral e Índice de Saúde da Rede](./farol-logo-r1-sidebar.png)

### Telemetria de Pacotes e Últimas Atividades
![Telemetria de Pacotes e Últimas Atividades](./farol-audit-r1-dashboard.png)

### Meu Roteador e Geração de Placa QR Code
![Meu Roteador e Modal de Placa QR Code](./farol-logo-r1-qr-modal.png)

### Placa QR Code do Wi-Fi (Exportação PNG para Balcão/Recepção)
<p align="center">
  <img src="./farol-logo-r1-qr-export.png" alt="Placa QR Code do Wi-Fi exportada pelo Farol" width="320" />
</p>

### Relatórios, Diagnóstico Automático e Trilha de Auditoria
![Relatórios e Trilha de Auditoria](./farol-audit-r1-reports.png)

### Modo Demonstração e Reset Rápido
![Modal de Reset de Demonstração](./farol-audit-r1-reset-modal.png)

---

## Problema que o projeto resolve

Pequenos negócios, escolas e residências ficam presos entre dois extremos: ferramentas corporativas complexas demais para o dia a dia e roteadores comuns que não mostram quem está conectado, quem consome toda a banda ou quais aparelhos desconhecidos entraram na rede.

O Farol resolve essa lacuna entregando visibilidade ao vivo, organização simplificada por grupos e resposta rápida a incidentes em poucos cliques.

---

## Principais Funcionalidades

* **Visão Geral ao Vivo (30s):** atualização automática de métricas, Índice de Saúde da Rede (0 a 100), Resumo do Dia em linguagem direta, consumo por dispositivo, protocolos e portas.
* **Meu Roteador:** autorização do gateway local, visualização e troca de senha do Wi-Fi, geração de **Placa QR Code (PNG)** pronta para impressão, identificação amigável de dispositivos (batismo de IP/MAC/fabricante), priorização de banda (QoS simplificado), pausa temporária e expulsão/bloqueio de aparelhos.
* **Gerenciar Grupos (VLANs simplificadas):** criação de grupos personalizados com níveis de privilégio (*Vital / Essencial*, *Padrão / Interno* e *Restrito / Básico*). Dispositivos não classificados entram automaticamente em **Visitantes**, garantindo que a restrição fora do expediente bloqueie apenas grupos autorizados sem afetar equipamentos críticos (PDV, servidores e câmeras).
* **Raio-X do Dispositivo:** linha do tempo de domínios acessados, categorização de uso e registro de captura passiva via DNS e TLS SNI, preservando a criptografia HTTPS.
* **Alertas e Trilha de Auditoria:** agrupamento de incidentes com ações diretas (*Confiar e Batizar*, *Ver Atividade* ou *Expulsar*), registro cronológico de alterações administrativas e exportação completa em **PDF**.
* **Modo Técnico (TI):** visão avançada opcional que desbloqueia arquitetura *Antes x Depois* (VLANs e matriz de ACLs), configuração de endpoint do agente Linux e Plano de Testes operacional.

---

## Arquitetura

### MVP Validado (Laboratório)
* **Frontend:** React, TypeScript, Tailwind CSS, Recharts, jsPDF e geração local de QR Code.
* **Coleta Real em Linux:** micro-agente em Python utilizando `tshark` e tabela ARP (`ip neigh`) com leitura passiva de DNS e TLS SNI via API JSON local em ciclos de 30 segundos, somado a um motor de telemetria contínua (fallback) para demonstração web.

### Visão de Arquitetura Comercial
* **Conexão Zero-Config:** agente local estabelecendo túnel reverso criptografado (WebSocket/MQTT) com a nuvem, sem necessidade de DDNS ou abertura de portas no roteador.
* **Descoberta Automática:** mapeamento de ativos via ARP Scan, mDNS, UPnP e identificação de fabricante (OUI).
* **Integração de Rede:** operação embarcada em roteadores gerenciados com OpenWrt (`uci`/`ubus`) ou integração via API nativa em equipamentos MikroTik, UniFi e Omada.

---

## Autores

Desenvolvido por **Mateus** | Fortaleza, CE.
