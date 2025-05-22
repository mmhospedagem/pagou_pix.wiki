Este guia tem como objetivo mostrar como tornar o módulo **Pagou PIX** compatível com versões do PHP 7.4 e 8.1 no WHMCS.<br>
<br>
## ✅ Requisitos<br>
<br>
- Acesso ao **terminal do cPanel, Plesk** ou SSH<br>
- WHMCS instalado<br>
- PHP 7.4 ou 8.1 disponível no servidor<br>
- Composer instalado no ambiente<br>
<br>
## 📁 Caminho do Módulo<br>
<br>
O módulo fica localizado em:<br>
**modules/gateways/pagou_pix**
<br>

## 🛠️ Passo a Passo<br>
<br>
1. Acesse o diretório do módulo<br>
<br>
Entre no terminal do seu cPanel ou conecte-se via SSH e vá até o diretório do módulo:<br>
<br>
`bash
cd public_html/modules/gateways/pagou_pix`
<br>
2. Remova os arquivos que causam incompatibilidade<br>
Delete os arquivos da pasta vendor/ e o composer.lock, que podem conter dependências travadas em versões incompatíveis:<br>
**rm -rf vendor**<br>
**rm -f composer.lock**<br>
<br>
3. Atualize as dependências com o Composer<br>
Execute o comando abaixo para reinstalar as dependências compatíveis com a versão atual do PHP:<br>
<br>
**composer update**<br>
O Composer irá instalar as dependências corretas com base na versão do PHP ativa no terminal.