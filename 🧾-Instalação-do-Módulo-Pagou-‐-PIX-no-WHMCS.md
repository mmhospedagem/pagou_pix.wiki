Este guia é para quem não tem experiência técnica com programação. Basta seguir os passos exatamente como está e você conseguirá instalar o módulo com sucesso.<br>
<br>
**✅ O que é o módulo Pagou - PIX?**<br>
Esse módulo permite que seus clientes paguem suas faturas no WHMCS via PIX, usando QRCode, chave PIX ou código de cópia e cola, com confirmação automática.<br>
<br>
**📦 O que vem no módulo**
Quando você baixar e extrair o módulo, verá os seguintes arquivos e pastas:<br>
<br>
PAGOU_PIX/<br>
├── includes/hooks/pagou_pix.php       **← Hook de integração**<br>
├── modules/gateways/pagou_pix/         **← Pasta do gateway**<br>
    └── (arquivos internos do gateway)<br>
├── modules/gateways/pagou_pix.php      **← Arquivo principal**<br>
├── pagou_pix.php                       **← Página pública (exibe QR Code)**<br>
└── README.md<br>
<br>
**📥 PASSO 1 — Baixar o módulo**<br>
1. Acesse o repositório do GitHub:<br>
👉 [https://github.com/mmhospedagem/pagou_pix](https://github.com/mmhospedagem/pagou_pix)<br>
2. Clique no botão verde **Code** e depois em **Download ZIP**<br>
3. Extraia o ZIP no seu computador (botão direito > Extrair aqui ou Extrair para...)<br>
<br>
**🌐 PASSO 2 — Enviar os arquivos para o servidor**<br>
Você vai precisar usar um programa de FTP como o **FileZilla**.<br>
1. **Abra o FileZilla** e conecte-se ao seu servidor com os dados de FTP (host, usuário e senha)<br>
2. Agora envie os arquivos para os seguintes locais:<br>
<br>
<table>
    <tr>
        <th scope="col">Arquivo ou Pasta</th>
        <th scope="col">Enviar para esta pasta no servidor WHMCS</th>
    </tr>
    <tr>
        <td>**pagou_pix.php** (arquivo solto)</td>
        <td>**/public_html/** ou raiz do WHMCS</td>
    </tr>
    <tr>
        <td>includes/hooks/pagou_pix.php</td>
        <td>/public_html/includes/hooks/</td>
    </tr>
    <tr>
        <td>**modules/gateways/pagou_pix/** (pasta inteira)</td>
        <td>/public_html/modules/gateways/</td>
    </tr>
    <tr>
        <td>modules/gateways/pagou_pix.php</td>
        <td>/public_html/modules/gateways/</td>
    </tr>
</table><br>
**⚙️ PASSO 3 — Ativar o módulo no WHMCS**<br>
1. Acesse seu WHMCS como administrador<br>
2. Vá até:<br>
    **Configurações > Pagamentos > Gateways de Pagamento**<br>
3. Clique em **Todos os gateways** e localize **Pagou - PIX**<br>
4. Clique em **Ativar**<br>
5. Preencha os dados da sua conta Pagou e clique em Salvar alterações<br>
<br>
**🎉 Pronto!**<br>
Agora seu WHMCS está pronto para receber pagamentos via **PIX com confirmação automática** usando o Pagou!