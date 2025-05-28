<html><head></head><body><h3>Plano de Aprendizado: Cybersecurity &amp; AI (M2 MacBook Air)</h3>
<p><strong>Última Atualização:</strong> {{dat/p>
<hr>
<h3>📑 Table of Contents</h3>
<ol>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#vis%C3%A3o-geral">Visão Geral</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#objetivos">Objetivos</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#cronograma-semanal">Cronograma Semanal</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#semanas-detalhadas">Semanas Detalhadas</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#recursos--links">Recursos &amp; Links</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#tracker-de-progresso">Tracker de Progresso</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#f%C3%B3rmula-de-progresso">Fórmula de Progresso</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#dicas-extras">Dicas Extras</a></p>
</li>
</ol>
<hr>
<h3>Visão Geral</h3>
<p>Esse plano de 12 semanas foi elaborado para te guiar de forma progressiva e estruturada no universo de segurança cibernética (cybersecurity) e inteligência artificial (AI/ML), aproveitando ao máximo os recursos do seu MacBook Air M2 com 8 GB de RAM. A cada semana, você vai avançar em conhecimentos fundamentais de Linux, ferramentas de pentesting, scripting em Python e aplicações práticas de AI/ML, tudo com foco em soluções gratuitas, compatíveis com Apple Silicon e ambientes em nuvem, minimizando a necessidade de VMs locais pesadas.</p>
<hr>
<h3>Objetivos</h3>
<ul>
<li>
<p><strong>Ambiente de Desenvolvimento:</strong> Configurar Homebrew, iTerm2, Oh My Zsh, Python 3 (via Brew), VS Code e GitHub Codespaces.</p>
</li>
<li>
<p><strong>Fundamentos Unix/Linux:</strong> Dominar navegação de arquivos, permissões, pipes, redirecionamentos e automações básicas.</p>
</li>
<li>
<p><strong>Pentesting Essencial:</strong> Aprender a usar Nmap, Wireshark, Burp Suite e outras ferramentas para reconhecimento, análise de tráfego e exploração de vulnerabilidades.</p>
</li>
<li>
<p><strong>Scripting em Python para Segurança:</strong> Criar scripts modulares para parsing de logs, automação de scans e detecção de padrões suspeitos.</p>
</li>
<li>
<p><strong>Labs Interativos Seguros:</strong> Praticar em plataformas como TryHackMe, Hack The Box e PortSwigger Web Security Academy, seguindo boas práticas éticas.</p>
</li>
<li>
<p><strong>Integração AI/ML:</strong> Utilizar PyTorch (MPS) em Colab e local, construir modelos simples para classificação e análise de dados de segurança.</p>
</li>
<li>
<p><strong>Projeto Final (Capstone):</strong> Consolidar tudo em um repositório GitHub organizado, com documentação completa e vídeo demonstrativo.</p>
</li>
</ul>
<hr>
<h3>🗺️ Fluxo de Dependências</h3>
<pre><code class="language-mermaid">flowchart LR
  subgraph Fundação
    A(Homebrew) --&gt; B(iTerm2 / Oh&nbsp;My&nbsp;Zsh)
    B --&gt; C(Python&nbsp;3 &amp; venv)
    C --&gt; D(VS&nbsp;Code)
    D --&gt; E(Git &amp; Codespaces)
  end

  subgraph Núcleo
    E --&gt; F(Linux&nbsp;Fundamentals)
    F --&gt; G(Python&nbsp;Basics)
    G --&gt; H(Cloud&nbsp;Labs&nbsp;&amp;&nbsp;CI)
  end

  subgraph Pentest_Path
    H --&gt; I(Nmap&nbsp;Recon)
    I --&gt; J(Wireshark&nbsp;Traffic)
    J --&gt; K(Web&nbsp;Hacking&nbsp;SQLi&nbsp;/&nbsp;XSS)
    K --&gt; L(TryHackMe&nbsp;Beginner)
  end

  subgraph AI_Path
    L --&gt; M(PyTorch&nbsp;MPS)
    M --&gt; N(Pandas&nbsp;Analysis)
    N --&gt; O(AI‑Security&nbsp;CLI)
  end

  O --&gt; P(Capstone&nbsp;Project)
  style Fundação fill:#F9F,stroke:#333,stroke-dasharray: 5 5
  style Núcleo fill:#BBF,stroke:#333,stroke-dasharray: 5 5
  style Pentest_Path fill:#BFB,stroke:#333,stroke-dasharray: 5 5
  style AI_Path fill:#FFB,stroke:#333,stroke-dasharray: 5 5
  style P fill:#FC9,stroke:#111
</code></pre>
<blockquote>
<p><em>Leia da esquerda para a direita: cada bloco depende da conclusão do anterior para aproveitar ferramentas ou conhecimentos configurados.</em></p>
</blockquote>
<h3>Cronograma Semanal</h3>

Semana | Foco | Entregáveis | Meta de Aprendizado Rápida
-- | -- | -- | --
1 | Setup & Shell | Screenshot do ambiente configurado | Terminal funcional com Zsh e VS Code integrado
2 | Fundamentos de Linux | Script de manipulação de arquivos | Completar Bandit Lv3 e entender pipes/redirecionamentos
3 | Python Básico | Parser de logs no GitHub | Extrair IPs e timestamps de arquivos de log
4 | Labs Cloud & CI/CD | PR com testes automatizados | Pipeline CI/CD executando testes via GitHub Actions
5 | Reconhecimento de Rede | Relatório Markdown do nmap | Identificar 5 hosts ativos e portas abertas
6 | Análise de Tráfego | PCAP anotado no repo | Capturar e filtrar tráfego HTTP/DNS
7 | Web Hacking (SQLi, XSS) | Post no blog sobre vulnerabilidades | Explorar e documentar SQLi e XSS em Juice Shop
8 | Labs Práticos (TryHackMe) | Case Study em Markdown | Capturar a primeira flag e documentar fluxo completo
9 | AI em M2 (PyTorch MPS) | Notebook Iris com MPS | Treinar Iris localmente usando GPU MPS
10 | Data Sec Analysis (Pandas) | Notebook de análise com plots | Visualizar portas mais frequentes gerando gráficos
11 | Script AI-Security | CLI script + modelo ML | Criar ferramenta que detecta anomalias em scans
12 | Capstone & Demonstração | Repo final + vídeo demo | Publicar projeto completo com README e demo gravado


<hr>
<h3>Semanas Detalhadas</h3>
<h4>Semana 1: Setup &amp; Shell</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Instalar e validar Homebrew, iTerm2, Oh My Zsh, Python 3 (via Brew), VS Code e GitHub Codespaces.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Ter um terminal personalizado, Python e VS Code funcionando perfeitamente, e um Codespace inicial criado.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Instalar Homebrew e conferir <code inline="">brew doctor</code>.</p>
</li>
<li>
<p><strong>Ter:</strong> Instalar iTerm2 e configurar Oh My Zsh (tema e plugins básicos).</p>
</li>
<li>
<p><strong>Qua:</strong> Instalar Python 3.9 via Brew, configurar <code inline="">python3 -m venv</code> e ativar ambiente virtual.</p>
</li>
<li>
<p><strong>Qui:</strong> Instalar VS Code via Brew Cask, adicionar <code inline="">code</code> no PATH.</p>
</li>
<li>
<p><strong>Sex:</strong> Criar repositório <code inline="">secai-week1</code>, clone local, abrir em Codespace.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Ao fim da semana, você deve executar <code inline="">brew list</code>, <code inline="">python3 --version</code> e <code inline="">code --version</code> sem erros.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/zdvdy0Ct0-g">Install Oh My Zsh to customize your terminal on Macbook M1/M2</a></p>
</li>
<li>
<p><a href="https://youtu.be/aKRYQsKR46I">Absolute BEGINNER Guide to the Mac OS Terminal</a></p>
</li>
<li>
<p><a href="https://youtu.be/3Lvew35xJOc">How to Install and Setup VS Code on Mac</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 2: Fundamentos de Linux</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Comandos básicos (<code inline="">ls</code>, <code inline="">cd</code>, <code inline="">mkdir</code>, <code inline="">rm</code>, <code inline="">mv</code>), permissões (<code inline="">chmod</code>, <code inline="">chown</code>), pipes (<code inline="">|</code>, <code inline="">tee</code>) e redirecionamentos (<code inline="">&gt;</code>, <code inline="">&gt;&gt;</code>), resolver Bandit Lv0–Lv3.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Navegar e manipular arquivos e diretórios com confiança e concluir os primeiros três níveis do Bandit.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Praticar navegação e manipulação de arquivos; criar árvore de diretórios complexa.</p>
</li>
<li>
<p><strong>Ter:</strong> Ajustar permissões de arquivos e testar acessos restritos.</p>
</li>
<li>
<p><strong>Qua:</strong> Usar pipes e redirecionamentos para combinar comandos; salvar resultados em arquivo.</p>
</li>
<li>
<p><strong>Qui:</strong> Conectar via SSH ao Bandit, documentar comandos e senhas níveis 0–3.</p>
</li>
<li>
<p><strong>Sex:</strong> Subir <code inline="">bandit_solutions.txt</code> ao repositório e atualizar o Notion.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Conseguir automatizar uma tarefa simples de backup via shell script.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/IVquJh3DXUA">Introduction to Linux and Basic Linux Commands for Beginners</a></p>
</li>
<li>
<p><a href="https://youtu.be/gd7BXuUQ91w">60 Linux Commands you NEED to know (in 10 minutes)</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 3: Python Básico</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Sintaxe Python, estruturas de controle (<code inline="">if</code>, <code inline="">for</code>, <code inline="">while</code>), módulos (<code inline="">argparse</code>), manipulação de strings e arquivos.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Desenvolver script <code inline="">log_parser.py</code> que extrai e contabiliza IPs e timestamps de logs.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Completar módulos 1–2 do curso Python do Kaggle; criar <code inline="">hello.py</code>.</p>
</li>
<li>
<p><strong>Ter:</strong> Implementar condicionais e loops para processar listas de dados.</p>
</li>
<li>
<p><strong>Qua:</strong> Adicionar <code inline="">argparse</code> para argumentos <code inline="">--input</code> e <code inline="">--output</code>.</p>
</li>
<li>
<p><strong>Qui:</strong> Incorporar regex para filtrar padrões de IP e timestamp.</p>
</li>
<li>
<p><strong>Sex:</strong> Commitar no repositório <code inline="">secai-week3</code> e registrar screenshots no Notion.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Script capaz de ler um arquivo de log (.log) e gerar CSV com colunas <code inline="">IP</code>,<code inline="">timestamp</code>.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p>[Python for Beginners – Full Course <a href="https://youtu.be/eWRfhZUzrAc">Programming Tutorial]</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 4: Labs Cloud &amp; CI/CD</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Utilizar GitHub Codespaces, escrever testes unitários com <code inline="">pytest</code>, configurar pipeline básico no GitHub Actions.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Workflow automatizado executando testes e reportando status no README.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Abrir <code inline="">secai-week3</code> em Codespace, instalar dependencies.</p>
</li>
<li>
<p><strong>Ter:</strong> Escrever testes para <code inline="">log_parser.py</code>, atingir ≥70% de cobertura.</p>
</li>
<li>
<p><strong>Qua:</strong> Criar <code inline="">.github/workflows/python.yml</code>, configurar jobs para Python 3.9 e 3.10.</p>
</li>
<li>
<p><strong>Qui:</strong> Adicionar badge de CI no README e validar runs bem-sucedidos.</p>
</li>
<li>
<p><strong>Sex:</strong> Documentar benefícios do CI/CD no Notion e marcar conclusão.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Pull Request com testes verde e badge visível.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/ljINpvCvHnQ">Part 1 - Your First GitHub Actions Workflow</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 5: Reconhecimento de Rede (Nmap)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Instalar Nmap, realizar host discovery, varredura de portas (<code inline="">-sS</code>,<code inline="">-sV</code>), fingerprint de SO (<code inline="">-O</code>).</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Identificar no mínimo 5 hosts ativos e documentar portas e serviços.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Instalar Nmap via Brew, rodar scan <code inline="">nmap -sL &lt;IP-range&gt;</code>.</p>
</li>
<li>
<p><strong>Ter:</strong> Executar <code inline="">nmap -sS -sV</code> sobre hosts identificados.</p>
</li>
<li>
<p><strong>Qua:</strong> Testar <code inline="">nmap -O --traceroute</code> e comparar resultados.</p>
</li>
<li>
<p><strong>Qui:</strong> Criar <code inline="">network_report.md</code> com tabela de serviços, versões e vulnerabilidades.</p>
</li>
<li>
<p><strong>Sex:</strong> Commitar relatório e atualizar tracker no Notion.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Markdown com tabela clara de host, porta, serviço e versão.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/Z_blIndZijU">Nmap Tutorial for Beginners</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 6: Análise de Tráfego (Wireshark)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Capturar pacotes, aplicar filtros avançados (HTTP, DNS, TLS), exportar PCAP e anotar.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Gerar e documentar PCAP com requisições HTTP e consultas DNS.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Instalar Wireshark e configurar permissões de captura.</p>
</li>
<li>
<p><strong>Ter:</strong> Capturar tráfego HTTP e salvar em <code inline="">week6_http.pcap</code>.</p>
</li>
<li>
<p><strong>Qua:</strong> Filtrar DNS (<code inline="">dns</code>) e TLS (<code inline="">tls</code>), comparar latências.</p>
</li>
<li>
<p><strong>Qui:</strong> Exportar PCAP anotado e criar <code inline="">wireshark_notes.md</code>.</p>
</li>
<li>
<p><strong>Sex:</strong> Subir arquivos no repo e registrar insights no Notion.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> PCAP+Markdown demonstrando entendimento de campos de protocolo.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/qTaOZrDnMzQ">Wireshark Tutorial for Beginners | Network Scanning Made Easy</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 7: Web Hacking (SQLi, XSS)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Explorar vulnerabilidades de SQLi e XSS em ambiente controlado, usando PortSwigger Web Security Academy e Juice Shop.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Executar e documentar um exploit SQLi e um XSS (refletido ou armazenado).</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Iniciar módulo SQL Injection na WebSec Academy.</p>
</li>
<li>
<p><strong>Ter:</strong> Realizar SQLi avançado (Union, Blind) e anotar payloads.</p>
</li>
<li>
<p><strong>Qua:</strong> Iniciar laboratório XSS, testar payloads refletidos e stored.</p>
</li>
<li>
<p><strong>Qui:</strong> Subir OWASP Juice Shop em Codespace e explorar vulnerabilidades.</p>
</li>
<li>
<p><strong>Sex:</strong> Publicar post no blog com screenshots e lessons learned.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Publicação explicativa das técnicas e riscos.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/95pEQiPgqpE">Hacking A Website w/ SQL Injection &amp; Cross Site Scripting</a></p>
</li>
<li>
<p><a href="https://youtu.be/5ZKmB_TPV9c">OWASP Juice Shop Practical Walkthrough</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 8: Labs Práticos (TryHackMe)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Executar path Complete Beginner no TryHackMe, aplicar fluxo Recon→Exploit→Post-Exploit.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Capturar a primeira flag e descrever todo o processo em Markdown.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Acessar TryHackMe e iniciar Complete Beginner.</p>
</li>
<li>
<p><strong>Ter:</strong> Documentar Recon com Nmap e enumeração de serviços.</p>
</li>
<li>
<p><strong>Qua:</strong> Explorar vulnerabilidade inicial (porta 22/SSH, 80/HTTP).</p>
</li>
<li>
<p><strong>Qui:</strong> Executar exploração e capturar flag.</p>
</li>
<li>
<p><strong>Sex:</strong> Subir <code inline="">tryhackme_case_study.md</code> com diagramas e reflexões.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Documento claro com etapas e capturas de tela.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/twKxUnZEi4Q">TryHackMe Complete Beginner Path walkthrough</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 9: AI em M2 (PyTorch MPS)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Configurar PyTorch com suporte MPS, treinar modelos pequenos em Colab e local.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Rodar treinamento Iris em GPU local (<code inline="">device="mps"</code>) e comparar com CPU.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Montar notebook Colab com PyTorch básico.</p>
</li>
<li>
<p><strong>Ter:</strong> Instalar PyTorch MPS local via Conda ou Brew.</p>
</li>
<li>
<p><strong>Qua:</strong> Adaptar código Colab para rodar localmente em MPS.</p>
</li>
<li>
<p><strong>Qui:</strong> Rodar benchmarks e registrar tempos.</p>
</li>
<li>
<p><strong>Sex:</strong> Commitar notebook Iris e benchmarks no repo.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Relatório comparativo CPU vs GPU MPS.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/KTd53vSHYoA">Install PyTorch on Apple Silicon Macs (M1, M2, M3, M4 ...)</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 10: Data Sec Analysis (Pandas)</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Usar Pandas para ingestão de CSV, limpeza, agregação (groupby) e plot com Matplotlib.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Criar gráficos de barras e pizza mostrando frequência de portas do scan Nmap.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Carregar CSV de <code inline="">network_report.md</code> em DataFrame.</p>
</li>
<li>
<p><strong>Ter:</strong> Limpar dados (dropna, conversão de tipos).</p>
</li>
<li>
<p><strong>Qua:</strong> Calcular estatísticas (contagem por porta).</p>
</li>
<li>
<p><strong>Qui:</strong> Gerar plots com Matplotlib (barras e pizza).</p>
</li>
<li>
<p><strong>Sex:</strong> Subir notebook e imagens de plots no repo.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Notebook interativo mostrando insights visuais.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/2uvysYbKdjM">Complete Python Pandas Data Science Tutorial!</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 11: Script AI-Security</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Desenvolver ferramenta CLI em Python, parse de argumentos, aplicar modelo de anomalia simples (IsolationForest).</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Script que recebe arquivo de logs ou CSV e retorna alertas de anomalia.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Esqueleto do CLI com <code inline="">argparse</code>.</p>
</li>
<li>
<p><strong>Ter:</strong> Implementar lógica básica de threshold para portas.</p>
</li>
<li>
<p><strong>Qua:</strong> Treinar modelo IsolationForest em dados de logs.</p>
</li>
<li>
<p><strong>Qui:</strong> Integrar modelo no CLI e gerar relatório.</p>
</li>
<li>
<p><strong>Sex:</strong> Commitar <code inline="">ai_security_cli.py</code> e documentar uso.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Ferramenta utilizada via <code inline="">python ai_security_cli.py --input data.csv</code>.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/FbEJN8FsJ9U">Argparse Basics - How I run my scripts via the Command Line</a></p>
</li>
<li>
<p><a href="https://youtu.be/XGHdHgMeymQ">Anomaly Detection with Isolation Forest in Python</a></p>
</li>
</ul>
</li>
</ul>
<h4>Semana 12: Capstone &amp; Demonstração</h4>
<ul>
<li>
<p><strong>Objetivos:</strong> Consolidar todos os códigos, criar documentação completa, gravar screencast demo.</p>
</li>
<li>
<p><strong>Meta da Semana:</strong> Ter repositório final público com README detalhado, scripts organizados e vídeo demo de 5 minutos.</p>
</li>
<li>
<p><strong>Cronograma Diário:</strong></p>
<ul>
<li>
<p><strong>Seg:</strong> Organizar estruturas de pasta (<code inline="">scripts/</code>, <code inline="">notebooks/</code>, <code inline="">reports/</code>).</p>
</li>
<li>
<p><strong>Ter:</strong> Escrever README geral explicando cada pasta e como executar.</p>
</li>
<li>
<p><strong>Qua:</strong> Planejar roteiro do vídeo demo (pontos a cobrir).</p>
</li>
<li>
<p><strong>Qui:</strong> Gravar screencast com OBS Studio ou similar.</p>
</li>
<li>
<p><strong>Sex:</strong> Publicar vídeo e gerar release no GitHub com link.</p>
</li>
</ul>
</li>
<li>
<p><strong>Meta de Resultado:</strong> Página do GitHub atraente e funcional para demonstrar suas habilidades.</p>
</li>
<li>
<p><strong>Recursos de Vídeo:</strong></p>
<ul>
<li>
<p><a href="https://youtu.be/kyS-MuOYkIQ">How to Record a Screencast Demo with OBS Studio</a></p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>Recursos &amp; Links</h3>
<ul>
<li>
<p><strong>Homebrew:</strong> <a href="https://brew.sh/">https://brew.sh/</a></p>
</li>
<li>
<p><strong>OverTheWire (Bandit):</strong> <a href="https://overthewire.org/">https://overthewire.org/</a></p>
</li>
<li>
<p><strong>TryHackMe:</strong> <a href="https://tryhackme.com/">https://tryhackme.com/</a></p>
</li>
<li>
<p><strong>PortSwigger Web Security Academy:</strong> <a href="https://portswigger.net/web-security-academy">https://portswigger.net/web-security-academy</a></p>
</li>
<li>
<p><strong>Google Colab:</strong> <a href="https://colab.research.google.com/">https://colab.research.google.com/</a></p>
</li>
<li>
<p><strong>GitHub Codespaces:</strong> <a href="https://github.com/features/codespaces">https://github.com/features/codespaces</a></p>
</li>
</ul>
<hr>
<h3>Tracker de Progresso</h3>
<ul>
<li></li>
</ul>
<hr>
<h3>Fórmula de Progresso</h3>
<blockquote>
<p><strong>Dica de Notion:</strong></p>
</blockquote>
<pre><code class="language-notion">prop("Completed Weeks") / prop("Total Weeks") * 100
</code></pre>
<hr>
<h3>Dicas Extras</h3>
<ul>
<li>
<p>Use atalhos do iTerm2 para navegar entre abas e painéis.</p>
</li>
<li>
<p>Explore plugins do Oh My Zsh (zsh-autosuggestions, zsh-syntax-highlighting).</p>
</li>
<li>
<p>Configure notificações do macOS para lembrar de commits diários.</p>
</li>
<li>
<p>Integre Notion com GitHub via Zapier para atualizar progresso automaticamente.</p>
</li>
</ul>
<hr>
<p>🔄 <em>Esse plano mais detalhado está no tamanho certo? Quer adicionar alguma seção ou aprofundar algum tópico?</em></p></body></html>### Plano de Aprendizado: Cybersecurity & AI (M2 MacBook Air)

**Última Atualização:** {{date}}

---

### 📑 Table of Contents

1. [[Visão Geral](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#vis%C3%A3o-geral)](#visão-geral)
2. [[Objetivos](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#objetivos)](#objetivos)
3. [[Cronograma Semanal](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#cronograma-semanal)](#cronograma-semanal)
4. [[Semanas Detalhadas](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#semanas-detalhadas)](#semanas-detalhadas)
5. [[Recursos & Links](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#recursos--links)](#recursos--links)
6. [[Tracker de Progresso](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#tracker-de-progresso)](#tracker-de-progresso)
7. [[Fórmula de Progresso](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#f%C3%B3rmula-de-progresso)](#fórmula-de-progresso)
8. [[Dicas Extras](https://chatgpt.com/g/g-p-68200709a3908191aa255507fbd0723c-girls-of-the-day/c/6836812b-3560-8004-b3d1-e7c3173f6752#dicas-extras)](#dicas-extras)

---

### Visão Geral

Esse plano de 12 semanas foi elaborado para te guiar de forma progressiva e estruturada no universo de segurança cibernética (cybersecurity) e inteligência artificial (AI/ML), aproveitando ao máximo os recursos do seu MacBook Air M2 com 8 GB de RAM. A cada semana, você vai avançar em conhecimentos fundamentais de Linux, ferramentas de pentesting, scripting em Python e aplicações práticas de AI/ML, tudo com foco em soluções gratuitas, compatíveis com Apple Silicon e ambientes em nuvem, minimizando a necessidade de VMs locais pesadas.

---

### Objetivos

* **Ambiente de Desenvolvimento:** Configurar Homebrew, iTerm2, Oh My Zsh, Python 3 (via Brew), VS Code e GitHub Codespaces.
* **Fundamentos Unix/Linux:** Dominar navegação de arquivos, permissões, pipes, redirecionamentos e automações básicas.
* **Pentesting Essencial:** Aprender a usar Nmap, Wireshark, Burp Suite e outras ferramentas para reconhecimento, análise de tráfego e exploração de vulnerabilidades.
* **Scripting em Python para Segurança:** Criar scripts modulares para parsing de logs, automação de scans e detecção de padrões suspeitos.
* **Labs Interativos Seguros:** Praticar em plataformas como TryHackMe, Hack The Box e PortSwigger Web Security Academy, seguindo boas práticas éticas.
* **Integração AI/ML:** Utilizar PyTorch (MPS) em Colab e local, construir modelos simples para classificação e análise de dados de segurança.
* **Projeto Final (Capstone):** Consolidar tudo em um repositório GitHub organizado, com documentação completa e vídeo demonstrativo.

---

### 🗺️ Fluxo de Dependências

```mermaid
flowchart LR
  subgraph Fundação
    A(Homebrew) --> B(iTerm2 / Oh My Zsh)
    B --> C(Python 3 & venv)
    C --> D(VS Code)
    D --> E(Git & Codespaces)
  end

  subgraph Núcleo
    E --> F(Linux Fundamentals)
    F --> G(Python Basics)
    G --> H(Cloud Labs & CI)
  end

  subgraph Pentest_Path
    H --> I(Nmap Recon)
    I --> J(Wireshark Traffic)
    J --> K(Web Hacking SQLi / XSS)
    K --> L(TryHackMe Beginner)
  end

  subgraph AI_Path
    L --> M(PyTorch MPS)
    M --> N(Pandas Analysis)
    N --> O(AI‑Security CLI)
  end

  O --> P(Capstone Project)
  style Fundação fill:#F9F,stroke:#333,stroke-dasharray: 5 5
  style Núcleo fill:#BBF,stroke:#333,stroke-dasharray: 5 5
  style Pentest_Path fill:#BFB,stroke:#333,stroke-dasharray: 5 5
  style AI_Path fill:#FFB,stroke:#333,stroke-dasharray: 5 5
  style P fill:#FC9,stroke:#111
```

> *Leia da esquerda para a direita: cada bloco depende da conclusão do anterior para aproveitar ferramentas ou conhecimentos configurados.*

### Cronograma Semanal

| Semana | Foco                       | Entregáveis                         | Meta de Aprendizado Rápida                              |
| ------ | -------------------------- | ----------------------------------- | ------------------------------------------------------- |
| 1      | Setup & Shell              | Screenshot do ambiente configurado  | Terminal funcional com Zsh e VS Code integrado          |
| 2      | Fundamentos de Linux       | Script de manipulação de arquivos   | Completar Bandit Lv3 e entender pipes/redirecionamentos |
| 3      | Python Básico              | Parser de logs no GitHub            | Extrair IPs e timestamps de arquivos de log             |
| 4      | Labs Cloud & CI/CD         | PR com testes automatizados         | Pipeline CI/CD executando testes via GitHub Actions     |
| 5      | Reconhecimento de Rede     | Relatório Markdown do nmap          | Identificar 5 hosts ativos e portas abertas             |
| 6      | Análise de Tráfego         | PCAP anotado no repo                | Capturar e filtrar tráfego HTTP/DNS                     |
| 7      | Web Hacking (SQLi, XSS)    | Post no blog sobre vulnerabilidades | Explorar e documentar SQLi e XSS em Juice Shop          |
| 8      | Labs Práticos (TryHackMe)  | Case Study em Markdown              | Capturar a primeira flag e documentar fluxo completo    |
| 9      | AI em M2 (PyTorch MPS)     | Notebook Iris com MPS               | Treinar Iris localmente usando GPU MPS                  |
| 10     | Data Sec Analysis (Pandas) | Notebook de análise com plots       | Visualizar portas mais frequentes gerando gráficos      |
| 11     | Script AI-Security         | CLI script + modelo ML              | Criar ferramenta que detecta anomalias em scans         |
| 12     | Capstone & Demonstração    | Repo final + vídeo demo             | Publicar projeto completo com README e demo gravado     |

---

### Semanas Detalhadas

#### Semana 1: Setup & Shell

* **Objetivos:** Instalar e validar Homebrew, iTerm2, Oh My Zsh, Python 3 (via Brew), VS Code e GitHub Codespaces.
* **Meta da Semana:** Ter um terminal personalizado, Python e VS Code funcionando perfeitamente, e um Codespace inicial criado.
* **Cronograma Diário:**

  * **Seg:** Instalar Homebrew e conferir `brew doctor`.
  * **Ter:** Instalar iTerm2 e configurar Oh My Zsh (tema e plugins básicos).
  * **Qua:** Instalar Python 3.9 via Brew, configurar `python3 -m venv` e ativar ambiente virtual.
  * **Qui:** Instalar VS Code via Brew Cask, adicionar `code` no PATH.
  * **Sex:** Criar repositório `secai-week1`, clone local, abrir em Codespace.
* **Meta de Resultado:** Ao fim da semana, você deve executar `brew list`, `python3 --version` e `code --version` sem erros.
* **Recursos de Vídeo:**

  * [[Install Oh My Zsh to customize your terminal on Macbook M1/M2](https://youtu.be/zdvdy0Ct0-g)](https://youtu.be/zdvdy0Ct0-g)
  * [[Absolute BEGINNER Guide to the Mac OS Terminal](https://youtu.be/aKRYQsKR46I)](https://youtu.be/aKRYQsKR46I)
  * [[How to Install and Setup VS Code on Mac](https://youtu.be/3Lvew35xJOc)](https://youtu.be/3Lvew35xJOc)

#### Semana 2: Fundamentos de Linux

* **Objetivos:** Comandos básicos (`ls`, `cd`, `mkdir`, `rm`, `mv`), permissões (`chmod`, `chown`), pipes (`|`, `tee`) e redirecionamentos (`>`, `>>`), resolver Bandit Lv0–Lv3.
* **Meta da Semana:** Navegar e manipular arquivos e diretórios com confiança e concluir os primeiros três níveis do Bandit.
* **Cronograma Diário:**

  * **Seg:** Praticar navegação e manipulação de arquivos; criar árvore de diretórios complexa.
  * **Ter:** Ajustar permissões de arquivos e testar acessos restritos.
  * **Qua:** Usar pipes e redirecionamentos para combinar comandos; salvar resultados em arquivo.
  * **Qui:** Conectar via SSH ao Bandit, documentar comandos e senhas níveis 0–3.
  * **Sex:** Subir `bandit_solutions.txt` ao repositório e atualizar o Notion.
* **Meta de Resultado:** Conseguir automatizar uma tarefa simples de backup via shell script.
* **Recursos de Vídeo:**

  * [[Introduction to Linux and Basic Linux Commands for Beginners](https://youtu.be/IVquJh3DXUA)](https://youtu.be/IVquJh3DXUA)
  * [[60 Linux Commands you NEED to know (in 10 minutes)](https://youtu.be/gd7BXuUQ91w)](https://youtu.be/gd7BXuUQ91w)

#### Semana 3: Python Básico

* **Objetivos:** Sintaxe Python, estruturas de controle (`if`, `for`, `while`), módulos (`argparse`), manipulação de strings e arquivos.
* **Meta da Semana:** Desenvolver script `log_parser.py` que extrai e contabiliza IPs e timestamps de logs.
* **Cronograma Diário:**

  * **Seg:** Completar módulos 1–2 do curso Python do Kaggle; criar `hello.py`.
  * **Ter:** Implementar condicionais e loops para processar listas de dados.
  * **Qua:** Adicionar `argparse` para argumentos `--input` e `--output`.
  * **Qui:** Incorporar regex para filtrar padrões de IP e timestamp.
  * **Sex:** Commitar no repositório `secai-week3` e registrar screenshots no Notion.
* **Meta de Resultado:** Script capaz de ler um arquivo de log (.log) e gerar CSV com colunas `IP`,`timestamp`.
* **Recursos de Vídeo:**

  * \[Python for Beginners – Full Course [Programming Tutorial\]](https://youtu.be/eWRfhZUzrAc)

#### Semana 4: Labs Cloud & CI/CD

* **Objetivos:** Utilizar GitHub Codespaces, escrever testes unitários com `pytest`, configurar pipeline básico no GitHub Actions.
* **Meta da Semana:** Workflow automatizado executando testes e reportando status no README.
* **Cronograma Diário:**

  * **Seg:** Abrir `secai-week3` em Codespace, instalar dependencies.
  * **Ter:** Escrever testes para `log_parser.py`, atingir ≥70% de cobertura.
  * **Qua:** Criar `.github/workflows/python.yml`, configurar jobs para Python 3.9 e 3.10.
  * **Qui:** Adicionar badge de CI no README e validar runs bem-sucedidos.
  * **Sex:** Documentar benefícios do CI/CD no Notion e marcar conclusão.
* **Meta de Resultado:** Pull Request com testes verde e badge visível.
* **Recursos de Vídeo:**

  * [[Part 1 - Your First GitHub Actions Workflow](https://youtu.be/ljINpvCvHnQ)](https://youtu.be/ljINpvCvHnQ)

#### Semana 5: Reconhecimento de Rede (Nmap)

* **Objetivos:** Instalar Nmap, realizar host discovery, varredura de portas (`-sS`,`-sV`), fingerprint de SO (`-O`).
* **Meta da Semana:** Identificar no mínimo 5 hosts ativos e documentar portas e serviços.
* **Cronograma Diário:**

  * **Seg:** Instalar Nmap via Brew, rodar scan `nmap -sL <IP-range>`.
  * **Ter:** Executar `nmap -sS -sV` sobre hosts identificados.
  * **Qua:** Testar `nmap -O --traceroute` e comparar resultados.
  * **Qui:** Criar `network_report.md` com tabela de serviços, versões e vulnerabilidades.
  * **Sex:** Commitar relatório e atualizar tracker no Notion.
* **Meta de Resultado:** Markdown com tabela clara de host, porta, serviço e versão.
* **Recursos de Vídeo:**

  * [[Nmap Tutorial for Beginners](https://youtu.be/Z_blIndZijU)](https://youtu.be/Z_blIndZijU)

#### Semana 6: Análise de Tráfego (Wireshark)

* **Objetivos:** Capturar pacotes, aplicar filtros avançados (HTTP, DNS, TLS), exportar PCAP e anotar.
* **Meta da Semana:** Gerar e documentar PCAP com requisições HTTP e consultas DNS.
* **Cronograma Diário:**

  * **Seg:** Instalar Wireshark e configurar permissões de captura.
  * **Ter:** Capturar tráfego HTTP e salvar em `week6_http.pcap`.
  * **Qua:** Filtrar DNS (`dns`) e TLS (`tls`), comparar latências.
  * **Qui:** Exportar PCAP anotado e criar `wireshark_notes.md`.
  * **Sex:** Subir arquivos no repo e registrar insights no Notion.
* **Meta de Resultado:** PCAP+Markdown demonstrando entendimento de campos de protocolo.
* **Recursos de Vídeo:**

  * [[Wireshark Tutorial for Beginners | Network Scanning Made Easy](https://youtu.be/qTaOZrDnMzQ)](https://youtu.be/qTaOZrDnMzQ)

#### Semana 7: Web Hacking (SQLi, XSS)

* **Objetivos:** Explorar vulnerabilidades de SQLi e XSS em ambiente controlado, usando PortSwigger Web Security Academy e Juice Shop.
* **Meta da Semana:** Executar e documentar um exploit SQLi e um XSS (refletido ou armazenado).
* **Cronograma Diário:**

  * **Seg:** Iniciar módulo SQL Injection na WebSec Academy.
  * **Ter:** Realizar SQLi avançado (Union, Blind) e anotar payloads.
  * **Qua:** Iniciar laboratório XSS, testar payloads refletidos e stored.
  * **Qui:** Subir OWASP Juice Shop em Codespace e explorar vulnerabilidades.
  * **Sex:** Publicar post no blog com screenshots e lessons learned.
* **Meta de Resultado:** Publicação explicativa das técnicas e riscos.
* **Recursos de Vídeo:**

  * [[Hacking A Website w/ SQL Injection & Cross Site Scripting](https://youtu.be/95pEQiPgqpE)](https://youtu.be/95pEQiPgqpE)
  * [[OWASP Juice Shop Practical Walkthrough](https://youtu.be/5ZKmB_TPV9c)](https://youtu.be/5ZKmB_TPV9c)

#### Semana 8: Labs Práticos (TryHackMe)

* **Objetivos:** Executar path Complete Beginner no TryHackMe, aplicar fluxo Recon→Exploit→Post-Exploit.
* **Meta da Semana:** Capturar a primeira flag e descrever todo o processo em Markdown.
* **Cronograma Diário:**

  * **Seg:** Acessar TryHackMe e iniciar Complete Beginner.
  * **Ter:** Documentar Recon com Nmap e enumeração de serviços.
  * **Qua:** Explorar vulnerabilidade inicial (porta 22/SSH, 80/HTTP).
  * **Qui:** Executar exploração e capturar flag.
  * **Sex:** Subir `tryhackme_case_study.md` com diagramas e reflexões.
* **Meta de Resultado:** Documento claro com etapas e capturas de tela.
* **Recursos de Vídeo:**

  * [[TryHackMe Complete Beginner Path walkthrough](https://youtu.be/twKxUnZEi4Q)](https://youtu.be/twKxUnZEi4Q)

#### Semana 9: AI em M2 (PyTorch MPS)

* **Objetivos:** Configurar PyTorch com suporte MPS, treinar modelos pequenos em Colab e local.
* **Meta da Semana:** Rodar treinamento Iris em GPU local (`device="mps"`) e comparar com CPU.
* **Cronograma Diário:**

  * **Seg:** Montar notebook Colab com PyTorch básico.
  * **Ter:** Instalar PyTorch MPS local via Conda ou Brew.
  * **Qua:** Adaptar código Colab para rodar localmente em MPS.
  * **Qui:** Rodar benchmarks e registrar tempos.
  * **Sex:** Commitar notebook Iris e benchmarks no repo.
* **Meta de Resultado:** Relatório comparativo CPU vs GPU MPS.
* **Recursos de Vídeo:**

  * [[Install PyTorch on Apple Silicon Macs (M1, M2, M3, M4 ...)](https://youtu.be/KTd53vSHYoA)](https://youtu.be/KTd53vSHYoA)

#### Semana 10: Data Sec Analysis (Pandas)

* **Objetivos:** Usar Pandas para ingestão de CSV, limpeza, agregação (groupby) e plot com Matplotlib.
* **Meta da Semana:** Criar gráficos de barras e pizza mostrando frequência de portas do scan Nmap.
* **Cronograma Diário:**

  * **Seg:** Carregar CSV de `network_report.md` em DataFrame.
  * **Ter:** Limpar dados (dropna, conversão de tipos).
  * **Qua:** Calcular estatísticas (contagem por porta).
  * **Qui:** Gerar plots com Matplotlib (barras e pizza).
  * **Sex:** Subir notebook e imagens de plots no repo.
* **Meta de Resultado:** Notebook interativo mostrando insights visuais.
* **Recursos de Vídeo:**

  * [[Complete Python Pandas Data Science Tutorial!](https://youtu.be/2uvysYbKdjM)](https://youtu.be/2uvysYbKdjM)

#### Semana 11: Script AI-Security

* **Objetivos:** Desenvolver ferramenta CLI em Python, parse de argumentos, aplicar modelo de anomalia simples (IsolationForest).
* **Meta da Semana:** Script que recebe arquivo de logs ou CSV e retorna alertas de anomalia.
* **Cronograma Diário:**

  * **Seg:** Esqueleto do CLI com `argparse`.
  * **Ter:** Implementar lógica básica de threshold para portas.
  * **Qua:** Treinar modelo IsolationForest em dados de logs.
  * **Qui:** Integrar modelo no CLI e gerar relatório.
  * **Sex:** Commitar `ai_security_cli.py` e documentar uso.
* **Meta de Resultado:** Ferramenta utilizada via `python ai_security_cli.py --input data.csv`.
* **Recursos de Vídeo:**

  * [[Argparse Basics - How I run my scripts via the Command Line](https://youtu.be/FbEJN8FsJ9U)](https://youtu.be/FbEJN8FsJ9U)
  * [[Anomaly Detection with Isolation Forest in Python](https://youtu.be/XGHdHgMeymQ)](https://youtu.be/XGHdHgMeymQ)

#### Semana 12: Capstone & Demonstração

* **Objetivos:** Consolidar todos os códigos, criar documentação completa, gravar screencast demo.
* **Meta da Semana:** Ter repositório final público com README detalhado, scripts organizados e vídeo demo de 5 minutos.
* **Cronograma Diário:**

  * **Seg:** Organizar estruturas de pasta (`scripts/`, `notebooks/`, `reports/`).
  * **Ter:** Escrever README geral explicando cada pasta e como executar.
  * **Qua:** Planejar roteiro do vídeo demo (pontos a cobrir).
  * **Qui:** Gravar screencast com OBS Studio ou similar.
  * **Sex:** Publicar vídeo e gerar release no GitHub com link.
* **Meta de Resultado:** Página do GitHub atraente e funcional para demonstrar suas habilidades.
* **Recursos de Vídeo:**

  * [[How to Record a Screencast Demo with OBS Studio](https://youtu.be/kyS-MuOYkIQ)](https://youtu.be/kyS-MuOYkIQ)

---

### Recursos & Links

* **Homebrew:** [https://brew.sh/](https://brew.sh/)
* **OverTheWire (Bandit):** [https://overthewire.org/](https://overthewire.org/)
* **TryHackMe:** [https://tryhackme.com/](https://tryhackme.com/)
* **PortSwigger Web Security Academy:** [https://portswigger.net/web-security-academy](https://portswigger.net/web-security-academy)
* **Google Colab:** [https://colab.research.google.com/](https://colab.research.google.com/)
* **GitHub Codespaces:** [https://github.com/features/codespaces](https://github.com/features/codespaces)

---

### Tracker de Progresso

*

---

### Fórmula de Progresso

> **Dica de Notion:**

```notion
prop("Completed Weeks") / prop("Total Weeks") * 100
```

---

### Dicas Extras

* Use atalhos do iTerm2 para navegar entre abas e painéis.
* Explore plugins do Oh My Zsh (zsh-autosuggestions, zsh-syntax-highlighting).
* Configure notificações do macOS para lembrar de commits diários.
* Integre Notion com GitHub via Zapier para atualizar progresso automaticamente.

---

🔄 *Esse plano mais detalhado está no tamanho certo? Quer adicionar alguma seção ou aprofundar algum tópico?*