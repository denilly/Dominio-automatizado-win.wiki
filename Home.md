<html>
<body>
<h1>📖 Documentação do Script DominioAutomatizado.ps1 - MS Windows</h1>
<p>
Este script é uma solução robusta para automação de ingresso, reaplicação e padronização de computadores
no domínio Active Directory, oferecendo um <strong>assistente gráfico em múltiplas etapas (Wizard)</strong>,
com validações avançadas, gerenciamento inteligente de OUs e grupos, definição de hostname e
padronização da descrição do equipamento no AD e localmente no Windows.
</p>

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
<p>Interface gráfica (GUI) intuitiva para seleção de OU e parâmetros do computador, com
<strong>autenticação segura via prompt nativo do Windows (Get-Credential)</strong>.</p>
</li>
<li>
<p>Opção de reinício automático após conclusão.</p>
</li>
<li>
<p>Suporte a <strong>LDAPS (porta 636)</strong> com fallback automático para
<strong>LDAP seguro (porta 389 com signing)</strong>, garantindo funcionamento
mesmo em máquinas recém-instaladas sem certificado de CA.</p>
</li>
<li>
<p>Lógica aprimorada para movimentação de objetos de computador em OUs via LDAP,
com maior tolerância a falhas transitórias.</p>
</li>

</ul>
<h3>🧭 Wizard gráfico e padronização</h3>
<ul>
<li><p>Assistente gráfico dividido em etapas (Boas-vindas, Hostname e Domínio).</p></li>
<li><p>Validação completa do hostname conforme padrão NetBIOS.</p></li>
<li><p>Alteração opcional do nome do computador antes do ingresso no domínio.</p></li>
<li><p>Definição obrigatória da descrição do equipamento.</p></li>
<li><p>Aplicação automática da descrição no Active Directory e localmente no Windows.</p></li>
</ul>
<h3>❓ Sistema de Ajuda Contextual (Help – botão “?”)</h3>

<p>
A partir da versão <strong>2.1</strong>, o script passa a contar com um
<strong>sistema de ajuda contextual nativo do Windows</strong>,
acessível através do botão <strong>“?”</strong> localizado na barra de título da janela.
</p>

<h4>Como utilizar</h4>
<ol>
<li>Clique no botão <strong>“?”</strong> na janela do assistente.</li>
<li>O cursor será alterado para o modo de ajuda.</li>
<li>Clique sobre qualquer campo do formulário para visualizar a descrição.</li>
</ol>

<h4>Tecnologia utilizada</h4>
<ul>
<li><strong>HelpProvider</strong> do Windows Forms (WinForms).</li>
<li>Integração direta com cada controle da interface gráfica.</li>
</ul>

<h4>Limitações técnicas (comportamento esperado)</h4>
<ul>
<li>O HelpProvider aceita <strong>apenas texto em linha única</strong>.</li>
<li>Quebras de linha (<code>\n</code> ou <code>`n</code>) são ignoradas.</li>
<li>Apenas a primeira linha será exibida.</li>
</ul>

<h4>Padrão adotado no projeto</h4>
<table border="1" cellpadding="6" cellspacing="0">
<tr>
<th>Tipo de informação</th>
<th>Componente utilizado</th>
</tr>
<tr>
<td>Descrição curta e objetiva</td>
<td>HelpProvider (botão “?”)</td>
</tr>
<tr>
<td>Exemplos e orientações adicionais</td>
<td>ToolTip (balão)</td>
</tr>
<tr>
<td>Mensagens longas ou alertas</td>
<td>MessageBox</td>
</tr>
</table>

<p>
Esse modelo garante compatibilidade total com o Windows,
clareza para o operador e padronização da experiência de uso.
</p>
<h3>🔐 Segurança, permissões e tratamento de erros</h3>
<ul>
<li><p>Verificação automática se o script está sendo executado como <strong>Administrador</strong>.</p></li>
<li><p>Bloqueio imediato da execução sem privilégios elevados.</p></li>
<li><p>Solicitação segura de credenciais apenas quando necessário.</p></li>
<li><p>Tratamento de erros comuns (computador já ingressado, grupo existente, permissões insuficientes).</p></li>
<li><p>Logs detalhados e coloridos em tempo real na interface gráfica.</p></li>
<li>
<p>Garantia de limpeza das credenciais em memória ao final da execução,
independentemente de sucesso, erro ou reinicialização, utilizando bloco
<strong>finally</strong>.</p>
</li>
<li>
<p>Controle aprimorado do fluxo de reinicialização para assegurar
a execução completa das rotinas de finalização.</p>
</li>
</ul>
<h3>🔑 Modelo de autenticação e segurança</h3>
<ul>
<li><p>O script <strong>não utiliza campos de usuário ou senha na interface gráfica</strong>.</p></li>
<li><p>A autenticação é realizada exclusivamente via
<strong>Get-Credential</strong>, utilizando o prompt seguro nativo do Windows.</p></li>
<li><p>As credenciais são armazenadas apenas em memória, no escopo do script,
e descartadas automaticamente ao final da execução.</p></li>
<li><p>Não há armazenamento de senhas em texto puro, arquivos ou logs.</p></li>
<li><p>Esse modelo reduz riscos de exposição de credenciais e segue boas práticas
de segurança corporativa.</p></li>
<li>
<p>As credenciais solicitadas via <strong>Get-Credential</strong> são
explicitamente descartadas da memória ao final do processo,
reforçando a segurança contra vazamentos acidentais.</p>
</li>
</ul>
<hr>
<h2><strong>2. Pré-requisitos</strong></h2>
<ul>
<li><p>PowerShell 5.1 ou superior (incluindo PowerShell 7+).</p></li>
<li><p><strong>Execução obrigatória como Administrador local.</strong></p></li>
<li><p>Credenciais de domínio com permissão para ingresso, movimentação de OU e alteração de grupos.</p></li>
<li><p>Acesso à rede do domínio e DNS configurado corretamente.</p></li>
<li><p>Para geração de .EXE: Python 3.8+ e ferramentas como auto-py-to-exe ou PyInstaller.</p></li>
<li>
<p>Conectividade com Domain Controllers via LDAPS (636) ou LDAP com signing (389).</p>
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
<p>Preenchimento de domínio, tipo de equipamento, OU e descrição do equipamento.</p>
</li>
<li>
<p>As credenciais de domínio são solicitadas de forma segura pelo Windows,
<strong>sem campos de usuário e senha na interface gráfica</strong>.</p>
</li>
</ul>
<h3>✅ Modo Executável (.EXE)</h3>
<ul>
<li>
<p>Após geração do EXE, executa com interface gráfica e solicitação automática de privilégios.</p>
</li>
</ul>
<hr>
<h2><strong>4. Fluxo de execução do Wizard</strong></h2>

<ol>
<li><strong>Boas-vindas</strong>
  <ul>
    <li>Apresentação das funcionalidades do script.</li>
    <li>Orientação ao operador sobre as etapas seguintes.</li>
  </ul>
</li>

<li><strong>Hostname</strong>
  <ul>
    <li>Opção de manter ou alterar o nome do computador.</li>
    <li>Validação completa do hostname (NetBIOS).</li>
    <li>Se necessário (ex.: renomeação ou reaplicação no domínio),
as credenciais são solicitadas via prompt seguro do Windows.</li>
  </ul>
</li>
<li><strong>Domínio</strong>
  <ul>
    <li>Seleção do tipo de equipamento (Cliente ou Servidor).</li>
    <li>Seleção da OU de destino.</li>
    <li>Definição obrigatória da descrição do equipamento.</li>
    <li>Ingresso ou reaplicação no domínio.</li>
    <li>Detecção automática do melhor método de conexão LDAP (LDAPS prioritário).</li>
    <li>Movimentação para OU e sincronização de grupos.</li>
  </ul>
</li>
</ol>
<hr>
<h2><strong>5. Geração de executável (.EXE) – Recomendado para distribuição</strong></h2>
<p>Para facilitar a execução em máquinas de usuários finais, converta o script em um arquivo executável (.EXE) utilizando <strong>auto-py-to-exe</strong> (interface gráfica para PyInstaller) ou PyInstaller diretamente.</p>
<h3>Passos recomendados:</h3>
<ol>
<li><strong>Instale o Python</strong> (versão 3.8 ou superior) e crie um ambiente virtual.</li>
<li><strong>Recomendação:</strong> Utilize a IDE <strong>PyCharm</strong> (Community ou Professional) para criar e gerenciar o projeto Python. Ela facilita a organização dos arquivos e a execução de comandos.</li>
<li>Crie um arquivo <code>DominioAutomatizado.py</code> simples que execute o PowerShell com o script principal. Exemplo de conteúdo do <code>DominioAutomatizado.py</code>:
   
```python
import subprocess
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

```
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
      <li>
          Advanced:
          <ul style="margin:0; padding-left:20px;">
              <li><strong>--uac-admin</strong> para solicitar privilégios</li>
              <li><strong>--version-file</strong> para adicionar informações de versão</li>
          </ul>
      </li>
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
<h2><strong>6. Estrutura e configurações</strong></h2>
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
<li><code>$EnableFileLog</code> – Habilita ou desabilita a geração de log em arquivo.</li>
<li><code>$LogDirectory</code> – Diretório selecionável para armazenamento dos logs.</li>
</ul>
<p><strong>Observação sobre $logoBase64 e $iconBase64:</strong> Podem ser geradas imagens personalizadas, logos ou marcas da empresa para uso nessas variáveis através da ferramenta online <a href="https://base64.guru/converter/encode/image" target="_blank">https://base64.guru/converter/encode/image</a>. Basta fazer upload da imagem desejada (recomendado PNG ou ICO para ícones) e copiar o código Base64 gerado para colar diretamente nas variáveis.</p>
</li>
<li>
<p><strong>Funções principais:</strong> validação do nome do computador,
detecção de DC e método LDAP (LDAPS / LDAP signing), ingresso no domínio,
movimentação resiliente do objeto para a OU, sincronização de grupos,
geração opcional de log em arquivo, renomeação, reinício controlado
e limpeza segura de credenciais em memória.</p>
</li>
</ul>
</body>
</html>

Aqui vão **exemplos práticos de mapeamento de OUs** para o script `DominioAutomatizado.ps1`. Essa seção refere-se à parte de configuração do script onde você pode definir as Unidades Organizacionais (OUs) e os grupos de segurança associados para cada tipo de computador (Cliente ou Servidor).

### Estrutura básica do mapeamento de OUs e grupos do AD

O script usa três dicionários ordenados:
- `$clienteMap` → para computadores do tipo **Cliente** (estações de trabalho).
- `$servidorMap` → para computadores do tipo **Servidor**.
- `$OUMap` → agrupa os dois mapas acima (não precisa editar diretamente).

Cada entrada contém:
- **Chave**: Nome amigável que aparecerá na combobox da GUI (ex: "DIR/FINANCEIRO").
- **Valor**: Um hashtable com:
  - `"DN"` → Distinguished Name completo da OU de destino.
  - `"Grupo"` → CN (Common Name) do grupo de segurança ao qual o computador será adicionado.

### Exemplos reais de mapeamento
<p>
O script realiza também a <strong>sincronização automática de grupos</strong>,
removendo o computador de grupos antigos gerenciados pelo script antes de adicioná-lo
ao grupo correspondente à OU selecionada, evitando permissões inconsistentes o que reforça a importância do mapeamento correto das OU's e grupos no dicionário deste script.
</p>

```powershell
# ----------------
# Tipo: Cliente
# ----------------
$clienteMap.Add("DIR/FINANCEIRO", @{
    "DN"    = "OU=Financeiro,OU=Diretoria,OU=Usuarios,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Workstations-Financeiro"
})

$clienteMap.Add("DIR/RH", @{
    "DN"    = "OU=RH,OU=Diretoria,OU=Usuarios,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Workstations-RH"
})

$clienteMap.Add("OPE/PRODUCAO", @{
    "DN"    = "OU=Producao,OU=Operacional,OU=Usuarios,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Workstations-Producao"
})

$clienteMap.Add("OPE/LOGISTICA", @{
    "DN"    = "OU=Logistica,OU=Operacional,OU=Usuarios,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Workstations-Logistica"
})

$clienteMap.Add("SUPORTE/TI", @{
    "DN"    = "OU=TI,OU=Suporte,OU=Usuarios,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Workstations-TI"
})

# ----------------
# Tipo: Servidor
# ----------------
$servidorMap.Add("SRV-PROD-WIN", @{
    "DN"    = "OU=Windows,OU=Producao,OU=Servidores,OU=TI,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Servidores-Producao-Win"
})

$servidorMap.Add("SRV-HML-WIN", @{
    "DN"    = "OU=Windows,OU=Homologacao,OU=Servidores,OU=TI,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Servidores-Homolog-Win"
})

$servidorMap.Add("SRV-PROD-LINUX", @{
    "DN"    = "OU=Linux,OU=Producao,OU=Servidores,OU=TI,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Servidores-Producao-Linux"
})

$servidorMap.Add("SRV-DB", @{
    "DN"    = "OU=Banco de Dados,OU=Producao,OU=Servidores,OU=TI,OU=Empresa,DC=contoso,DC=com"
    "Grupo" = "GRP-Servidores-DB"
})
```

### Dicas para personalizar

1. **Hierarquia de OUs**: Ajuste o caminho completo (`DN`) conforme a estrutura real do seu Active Directory.
2. **Nome amigável**: Use algo intuitivo para o time de Suporte de TI (ex: "DIR/FINANCEIRO" ou "Produção - Windows").
3. **Grupos de segurança**: Recomenda-se criar grupos específicos para delegação de GPOs (ex: aplicar políticas diferentes por departamento).
4. **Ordem**: Como é um `OrderedDictionary`, a ordem de adição será mantida na combobox da GUI.
5. **Comentários**: Você pode deixar linhas comentadas como exemplo (com `<# ... #>`) para facilitar futuras adições.

Com esses exemplos, você pode adaptar rapidamente ao seu ambiente. Basta substituir os valores no bloco de configuração do script marcado com `<--`.

<hr>
<h2><strong>7. Controle de logs (v2.1)</strong></h2>

<p>
A partir da versão 2.1, o script permite a geração opcional de logs em arquivo,
além da exibição em tempo real na interface gráfica.
</p>

<ul>
<li>O operador pode optar por gerar ou não o log persistente.</li>
<li>É possível selecionar o diretório de destino do arquivo.</li>
<li>O log inclui todas as etapas críticas do processo.</li>
<li>Ideal para auditoria, troubleshooting e ambientes corporativos.</li>
</ul>

<hr>
<h2><strong>8. Confiabilidade e boas práticas (v2.1)</strong></h2>

<ul>
<li>Uso de <strong>finally</strong> para garantir liberação de recursos sensíveis.</li>
<li>Fluxo de execução protegido contra interrupções por reinício.</li>
<li>Maior robustez em ambientes com DCs heterogêneos.</li>
<li>Compatível com ambientes recém-instalados ou sem CA corporativa.</li>
</ul>
