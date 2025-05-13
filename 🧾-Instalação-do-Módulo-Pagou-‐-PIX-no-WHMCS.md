Este guia é para quem não tem experiência técnica com programação. Basta seguir os passos exatamente como está e você conseguirá instalar o módulo com sucesso.

**✅ O que é o módulo Pagou - PIX?**
Esse módulo permite que seus clientes paguem suas faturas no WHMCS via PIX, usando QRCode, chave PIX ou código de cópia e cola, com confirmação automática.

**📦 O que vem no módulo**
Quando você baixar e extrair o módulo, verá os seguintes arquivos e pastas:

PAGOU_PIX/<br>
├── includes/hooks/pagou_pix.php       **← Hook de integração**<br>
├── modules/gateways/pagou_pix/         **← Pasta do gateway**<br>
│   └── (arquivos internos do gateway)<br>
├── modules/gateways/pagou_pix.php      **← Arquivo principal**<br>
├── pagou_pix.php                       **← Página pública (exibe QR Code)**<br>
└── README.md<br>

**📥 PASSO 1 — Baixar o módulo**
1. Acesse o repositório do GitHub:
👉 [https://github.com/mmhospedagem/pagou_pix](https://github.com/mmhospedagem/pagou_pix)
2. Clique no botão verde **“Code”** e depois em **“Download ZIP”**
3. Extraia o ZIP no seu computador (botão direito > “Extrair aqui” ou “Extrair para...”)

**🌐 PASSO 2 — Enviar os arquivos para o servidor**
Você vai precisar usar um programa de FTP como o **FileZilla**.
1. **Abra o FileZilla** e conecte-se ao seu servidor com os dados de FTP (host, usuário e senha)
2. Agora envie os arquivos para os seguintes locais: