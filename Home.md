<html>
<body>
<h1>✅ Documentação do Script DominioAutomatizado.ps1 - MS Windows</h1>
<p>Este script é uma solução robusta para automação de ingresso no domínio Active Directory, movimentação de objetos e adição a grupos, com foco em segurança, interface gráfica e flexibilidade.</p>
<h2><strong>1. Funcionalidades principais</strong></h2>
<h3>✅ Ingresso e gerenciamento no domínio</h3>
<ul>
<li>
<p>Realiza <strong>ingresso automático</strong> no domínio Active Directory.</p>
</li>
<li>
<p>Move o objeto do computador para a <strong>Unidade Organizacional (OU)</strong> específica.</p>
</li>
<li>
<p>Adiciona o computador ao <strong>grupo de segurança</strong> correspondente.</p>
</li>
<li>
<p>Detecta automaticamente Domain Controllers disponíveis via LDAPS.</p>
</li>
<li>
<p>Interface gráfica (GUI) intuitiva para preenchimento de credenciais e seleção de OU.</p>
</li>
<li>
<p>Opção de reinício automático após conclusão.</p>
</li>
</ul>
<h3>✅ Segurança e tratamento de erros</h3>
<ul>
<li>
<p>Utiliza credenciais seguras e teste de conectividade LDAPS.</p>
</li>
<li>
<p>Tratamento de erros comuns (ex.: computador já no grupo).</p>
</li>
<li>
<p>Logs em tempo real na interface gráfica.</p>
</li>
</ul>
<hr>
<h2><strong>2. Pré-requisitos</strong></h2>
<ul>
<li>
<p>PowerShell 5.1 ou superior (incluindo PowerShell 7+).</p>
</li>
<li>
<p>Permissões de administrador de domínio para ingresso e movimentação.</p>
</li>
<li>
<p>Acesso à rede do domínio e DNS configurado corretamente.</p>
</li>
<li>
<p>Para geração de .EXE: Python 3.8+ e ferramentas como auto-py-to-exe ou PyInstaller.</p>
</li>
</ul>
<hr>
<h2><strong>3. Modos de operação</strong></h2>
<h3>✅ Modo Interativo (GUI)</h3>
<ul>
<li>
<p>Executa o script diretamente e abre a interface gráfica.</p>
</li>
<li>
<p>Preenchimento de domínio, usuário, senha e seleção de tipo/OU.</p>
</li>
</ul>
<h3>✅ Modo Executável (.EXE)</h3>
<ul>
<li>
<p>Após geração do EXE, executa com interface gráfica e solicitação automática de privilégios.</p>
</li>
</ul>
<hr>
<h2><strong>4. Geração de executável (.EXE) – Recomendado para distribuição</strong></h2>
<p>Para facilitar a execução em máquinas de usuários finais, converta o script em um arquivo executável (.EXE) utilizando <strong>auto-py-to-exe</strong> (interface gráfica para PyInstaller) ou PyInstaller diretamente.</p>
<h3>Passos recomendados:</h3>
<ol>
<li><strong>Instale o Python</strong> (versão 3.8 ou superior) e crie um ambiente virtual.</li>
<li><strong>Recomendação:</strong> Utilize a IDE <strong>PyCharm</strong> (Community ou Professional) para criar e gerenciar o projeto Python. Ela facilita a organização dos arquivos e a execução de comandos.</li>
<li>Crie um arquivo <code>DominioAutomatizado.py</code> simples que execute o PowerShell com o script principal. Exemplo de conteúdo do <code>DominioAutomatizado.py</code>:
   <pre><code>import subprocess
import os
import sys

def main():
    script_name = "DominioAutomatizado.ps1"

    # Caminho correto mesmo após empacotar em EXE
    base_dir = sys._MEIPASS if getattr(sys, "frozen", False) else os.path.dirname(os.path.abspath(__file__))
    ps_path = os.path.join(base_dir, script_name)

    subprocess.run(
        ["powershell.exe", "-NoProfile", "-ExecutionPolicy", "Bypass", "-File", ps_path],
        creationflags=subprocess.CREATE_NO_WINDOW
    )

if __name__ == "__main__":
    main()
   </code></pre>
</li>
<li><strong>Organize os arquivos no mesmo diretório do projeto PyCharm:</strong>
   <ul>
   <li><code>DominioAutomatizado.ps1</code> (o script principal)</li>
   <li><code>DominioAutomatizado.py</code> (o wrapper acima)</li>
   <li><code>icone.ico</code> (ícone personalizado para o EXE)</li>
   <li><code>version.txt</code> (arquivo opcional com informações de versão para o executável)</li>
   </ul>
</li>
<li>Instale o <strong>auto-py-to-exe</strong>:
   <pre><code>pip install auto-py-to-exe</code></pre>
</li>
<li>Execute o <strong>auto-py-to-exe</strong>:
   <pre><code>auto-py-to-exe</code></pre>
   <ul>
   <li>Selecione o arquivo <code>DominioAutomatizado.py</code>.</li>
   <li>Configurações recomendadas:
      <ul>
      <li>One File</li>
      <li>Window Based (hide the console)</li>
      <li>Ícone: selecione <code>icone.ico</code></li>
      <li>Additional Files: adicione <code>DominioAutomatizado.ps1</code></li>
      <li>Advanced: <strong>--uac-admin</strong> para solicitar privilégios</li>
      </ul>
   </li>
   <li>Clique em "Convert .py to .exe".</li>
   </ul>
</li>
</ol>
<p>Alternativamente, use PyInstaller via linha de comando (exemplo):
<pre><code>pyinstaller --noconfirm --onefile --windowed --icon "icone.ico" --version-file "version.txt" --uac-admin --add-data "DominioAutomatizado.ps1;." "DominioAutomatizado.py"
</code></pre>
<p><strong>Explicação das flags principais:</strong></p>
<ul>
<li><code>--onefile</code>: Gera um único arquivo EXE.</li>
<li><code>--windowed</code>: Evita abrir console ao executar (ideal para GUI).</li>
<li><code>--icon</code>: Define o ícone do EXE.</li>
<li><code>--version-file</code>: Adiciona informações de versão.</li>
<li><code>--uac-admin</code>: Solicita elevação de privilégios automaticamente.</li>
<li><code>--add-data</code>: Inclui o arquivo <code>.ps1</code> dentro do EXE.</li>
</ul>
<p>O executável final será gerado na pasta <code>dist/</code>.</p>
<hr>
<h2><strong>5. Estrutura e configurações</strong></h2>
<ul>
<li>
<p><strong>Variáveis principais configuráveis no início do script:</strong></p>
<ul>
<li><code>$ScriptVersion</code> – Versão do script.</li>
<li><code>$ScriptRevision</code> – Data de revisão.</li>
<li><code>$LicencaGPL</code> – Licença utilizada.</li>
<li><code>$TextForm</code> e <code>$TextFormTitle</code> – Títulos do formulário GUI.</li>
<li><code>$logoBase64</code> – Imagem do logo em formato Base64.</li>
<li><code>$iconBase64</code> – Ícone da janela em formato Base64.</li>
<li><code>$domainFQDN</code> – Domínio padrão (FQDN) para conexão e busca LDAP.</li>
<li><code>$domainTxtBoxEnable</code> – Habilita/desabilita o campo de domínio no formulário (0 = desabilitado, 1 = habilitado).</li>
<li><code>$tipoCBoxEnable</code> – Habilita/desabilita o campo de tipo de equipamento no formulário.</li>
<li><code>$OUMap</code>, <code>$clienteMap</code> e <code>$servidorMap</code> – Mapeamento de OUs e grupos de segurança para cada tipo de computador (Cliente/Servidor).</li>
</ul>
<p><strong>Observação sobre $logoBase64 e $iconBase64:</strong> Podem ser geradas imagens personalizadas, logos ou marcas da empresa para uso nessas variáveis através da ferramenta online <a href="https://base64.guru/converter/encode/image" target="_blank">https://base64.guru/converter/encode/image</a>. Basta fazer upload da imagem desejada (recomendado PNG ou ICO para ícones) e copiar o código Base64 gerado para colar diretamente nas variáveis.</p>
</li>
<li>
<p><strong>Funções principais:</strong> detecção de DC, ingresso no domínio, movimentação do objeto para a OU e adição ao grupo de segurança relacionado.</p>
</li>
</ul>
</body>
</html>