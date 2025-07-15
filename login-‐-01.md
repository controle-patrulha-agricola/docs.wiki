<html>
<body>
<!--StartFragment--><h1 data-start="328" data-end="362">Fluxo de Login - Sistema Colmeia</h1>
<h2 data-start="364" data-end="392">1️⃣ Criação da prefeitura</h2>
<ul data-start="394" data-end="801">
<li data-start="394" data-end="479">
<p data-start="396" data-end="479">O suporte Colmeia (Lorenzo) cria uma nova prefeitura, por exemplo <code data-start="462" data-end="478">Sertão Santana</code>.</p>
</li>
<li data-start="481" data-end="603">
<p data-start="483" data-end="603">Endpoint usado:<br>
POST /prefeituras<br data-start="518" data-end="521">
Corpo:<br>
{<br>
"nome": "Sertão Santana",<br>
"dominio": "sertao.colmeia.com"<br>
}</p>
</li>
<li data-start="605" data-end="801">
<p data-start="607" data-end="661">Ao criar a prefeitura, o backend cria automaticamente:</p>
<ul data-start="664" data-end="801">
<li data-start="664" data-end="747">
<p data-start="666" data-end="747">Um usuário <code data-start="677" data-end="684">admin</code> com role <code data-start="694" data-end="701">admin</code> e senha forte única, controlada pelo suporte.</p>
</li>
<li data-start="750" data-end="801">
<p data-start="752" data-end="801">Nenhum e-mail é enviado para o Tom neste momento.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="803" data-end="806">
<h2 data-start="808" data-end="843">2️⃣ Acesso do Lorenzo como admin</h2>
<ul data-start="845" data-end="1010">
<li data-start="845" data-end="883">
<p data-start="847" data-end="883">Lorenzo acessa <code data-start="862" data-end="882">sertao.colmeia.com</code>.</p>
</li>
<li data-start="884" data-end="953">
<p data-start="886" data-end="901">Faz login como:</p>
<ul data-start="904" data-end="953">
<li data-start="904" data-end="923">
<p data-start="906" data-end="923">Username: <code data-start="916" data-end="923">admin</code></p>
</li>
<li data-start="926" data-end="953">
<p data-start="928" data-end="953">Senha: senha forte gerada</p>
</li>
</ul>
</li>
<li data-start="955" data-end="1010">
<p data-start="957" data-end="1010">O backend emite cookie HttpOnly com o JWT do <code data-start="1002" data-end="1009">admin</code>.</p>
</li>
</ul>
<hr data-start="1012" data-end="1015">
<h2 data-start="1017" data-end="1050">3️⃣ Criação do funcionário Tom</h2>
<ul data-start="1052" data-end="1497">
<li data-start="1052" data-end="1109">
<p data-start="1054" data-end="1109">Já logado como <code data-start="1069" data-end="1076">admin</code>, Lorenzo cria o funcionário Tom.</p>
</li>
<li data-start="1111" data-end="1264">
<p data-start="1113" data-end="1264">Endpoint usado:<br>
POST /funcionarios<br data-start="1149" data-end="1152">
Corpo:<br>
{<br>
"nome": "Tom",<br>
"username": "tom",<br>
"email": "<a data-start="1221" data-end="1238" class="cursor-pointer" rel="noopener">tom@sertao.gov.br</a>",<br>
"role": "admin"<br>
}</p>
</li>
<li data-start="1266" data-end="1378">
<p data-start="1268" data-end="1378">O backend cria o Tom com status <code data-start="1300" data-end="1310">pendente</code>, gera um token de ativação de uso único e validade curta (ex: 24h).</p>
</li>
<li data-start="1380" data-end="1497">
<p data-start="1382" data-end="1497">O sistema envia um e-mail de ativação para o Tom com link:<br>
Exemplo:<br>
<a data-start="1454" data-end="1497" rel="noopener" target="_new" class="cursor-pointer">https://sertao.colmeia.com/ativar?token=XYZ</a></p>
</li>
</ul>
<hr data-start="1499" data-end="1502">
<h2 data-start="1504" data-end="1533">4️⃣ Primeiro acesso do Tom</h2>
<ul data-start="1535" data-end="1688">
<li data-start="1535" data-end="1575">
<p data-start="1537" data-end="1575">Tom abre o link do e-mail de ativação.</p>
</li>
<li data-start="1576" data-end="1614">
<p data-start="1578" data-end="1614">A página de ativação valida o token.</p>
</li>
<li data-start="1615" data-end="1644">
<p data-start="1617" data-end="1644">Tom define sua senha forte.</p>
</li>
<li data-start="1645" data-end="1688">
<p data-start="1647" data-end="1688">A conta de Tom fica marcada como <code data-start="1680" data-end="1687">ativa</code>.</p>
</li>
</ul>
<hr data-start="1690" data-end="1693">
<h2 data-start="1695" data-end="1729">5️⃣ Remoção do admin temporário</h2>
<ul data-start="1731" data-end="1925">
<li data-start="1731" data-end="1836">
<p data-start="1733" data-end="1836">Assim que Tom confirma que consegue logar com seu usuário real, o <code data-start="1799" data-end="1806">admin</code> temporário deve ser removido.</p>
</li>
<li data-start="1838" data-end="1891">
<p data-start="1840" data-end="1891">Endpoint usado:<br>
DELETE /funcionarios/{uuid-admin}</p>
</li>
<li data-start="1893" data-end="1925">
<p data-start="1895" data-end="1925">Assim não fica backdoor ativo.</p>
</li>
</ul>
<hr data-start="1927" data-end="1930">
<h2 data-start="1932" data-end="1956">🔐 Segurança do fluxo</h2>
<ul data-start="1958" data-end="2400">
<li data-start="1958" data-end="2040">
<p data-start="1960" data-end="2040">O <code data-start="1962" data-end="1969">admin</code> existe apenas como fallback técnico, com senha única e validade curta.</p>
</li>
<li data-start="2041" data-end="2088">
<p data-start="2043" data-end="2088">Tokens de ativação têm expiração e uso único.</p>
</li>
<li data-start="2089" data-end="2140">
<p data-start="2091" data-end="2140">Rate limit para login, ativação e reset de senha.</p>
</li>
<li data-start="2141" data-end="2210">
<p data-start="2143" data-end="2210">Auditoria: registrar quem cria, ativa, deleta e quem tenta acessar.</p>
</li>
<li data-start="2211" data-end="2264">
<p data-start="2213" data-end="2264">JWT salvo em cookie HttpOnly. Nada de localStorage.</p>
</li>
<li data-start="2265" data-end="2339">
<p data-start="2267" data-end="2339">Respostas genéricas em login/reset para evitar vazamento de informações.</p>
</li>
<li data-start="2340" data-end="2400">
<p data-start="2342" data-end="2400">Recomenda-se 2FA opcional para <code data-start="2373" data-end="2380">admin</code> e cargos sensíveis.</p>
</li>
</ul>
<hr data-start="2402" data-end="2405">
<h2 data-start="2407" data-end="2431">Endpoints necessários</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Método | Endpoint | Descrição
-- | -- | --
POST | /prefeituras | Cria nova prefeitura, gera admin técnico
POST | /auth/login | Login do usuário (admin ou funcionário real)
POST | /funcionarios | Criação de funcionário (Tom)
POST | /auth/send-activation | Envia link de ativação
POST | /auth/activate | Ativa conta e define senha
POST | /auth/logout | Logout (opcional, invalida cookie)
DELETE | /funcionarios/{uuid} | Remove admin temporário
POST | /auth/password-reset-request | Solicita reset de senha
POST | /auth/password-reset | Troca senha com token de reset

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3060" data-end="3063">
<h2 data-start="3065" data-end="3095">Resumo de melhores práticas</h2>
<ul data-start="3097" data-end="3483">
<li data-start="3097" data-end="3150">
<p data-start="3099" data-end="3150">Senha do <code data-start="3108" data-end="3115">admin</code> deve ser randômica, única e curta.</p>
</li>
<li data-start="3151" data-end="3218">
<p data-start="3153" data-end="3218"><code data-start="3153" data-end="3160">admin</code> deve ser removido assim que o usuário real estiver ativo.</p>
</li>
<li data-start="3219" data-end="3254">
<p data-start="3221" data-end="3254">Tokens devem ter expiração curta.</p>
</li>
<li data-start="3255" data-end="3305">
<p data-start="3257" data-end="3305">Auditoria para rastrear todas as ações críticas.</p>
</li>
<li data-start="3306" data-end="3351">
<p data-start="3308" data-end="3351">Subdomínio identifica a prefeitura correta.</p>
</li>
<li data-start="3352" data-end="3430">
<p data-start="3354" data-end="3430">Restringir auto-registro: somente usuários com permissão podem criar outros.</p>
</li>
<li data-start="3431" data-end="3483">
<p data-start="3433" data-end="3483">Usar cookie HttpOnly para JWT, nunca localStorage.</p>
</li>
</ul>
<hr data-start="3485" data-end="3488">
<p data-start="3490" data-end="3677" data-is-last-node="" data-is-only-node="">Pronto, Mr Albatroz: agora é <strong data-start="3519" data-end="3578">só copiar tu</strong></p><!--EndFragment-->
</body>
</html>