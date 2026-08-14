# **🏢 Módulo 01: Sistemas ERP & Web**

Projetos de integração web, componentes para TOTVS Protheus (ADVPL/TL++), Three.js e interfaces modernas.

## **📌 O Desafio de Negócio e a Solução**

Este repositório consolida a primeira etapa do meu portfólio de Engenharia de Software. O foco principal é a **modernização da Experiência do Usuário (UX)** dentro de ecossistemas corporativos pesados.

**O Problema:** Em rotinas *Batch* de processamento intensivo no ERP (como fechamento de folha, recálculo de custo médio ou simulações contábeis), a interface padrão geralmente não fornece um feedback visual claro e dinâmico, gerando ociosidade produtiva e ansiedade operacional no usuário final.

**A Solução:** Utilizando o motor **T-WebEngine**, criei uma suíte de interfaces assíncronas e componentes visuais (2D e 3D) que rodam diretamente sobre o navegador embutido do Protheus. Estes widgets informam o progresso da rotina em tempo real, enquanto apresentam métricas institucionais e gráficos interativos, transformando o tempo de espera em uma experiência de imersão (UX Premium).

> 🛡️ **Nota de Governança e Compliance (White-Label):** \> Todos os códigos deste repositório foram rigorosamente sanitizados. Para preservar a LGPD e acordos de confidencialidade (NDA) de projetos reais, nomes de empresas, IPs e lógicas proprietárias foram substituídos pela marca fictícia **NEXUS** corporativa, mantendo intacta apenas a integridade técnica da engenharia de software e integração.

## **🧩 Catálogo de Componentes (A Vitrine)**

### **1\. ☕ Nexus Coffee (Widget Agro / Indústria Alimentícia)**

Focado em operações de manufatura, distribuição e agronegócio, convertendo espera em vitrine de produtos.

* **Técnica:** Pré-carregamento assíncrono (Preload) de imagens de alta resolução via CDN e Máquinas de Estado (runSequence).  
* **Performance:** Remoção de payloads pesados de *Base64*. Transições CSS de hardware-acceleration evitam *flickering* (telas brancas) e reduzem o consumo de RAM do Client.  
* **Arquivo:** [custom.libCAFE.HTMLprogress.html](http://docs.google.com/custom.libCAFE.HTMLprogress.html)

### **2\. ⚓ Nexus Maritime (Widget Offshore / Óleo & Gás)**

Focado em empresas de navegação e apoio marítimo. Demonstra alta capacidade de manipulação de vetores.

* **Técnica:** Uso de SVG In-line puro estruturado por camadas.  
* **Performance:** Animações cênicas fluidas (pássaros, ondas e embarcação) executadas **100% em CSS** (@keyframes), poupando a thread do JavaScript e a CPU do AppServer.  
* **Arquivo:** [custom.libMARITIME.HTMLprogress.html](http://docs.google.com/custom.libMARITIME.HTMLprogress.html)

### **3\. 🌪️ Nexus Analytics (Dashboard de Simulação 3D)**

Representação visual avançada de dados complexos no ERP, útil para mapeamento ambiental, clima e telemetria.

* **Técnica:** Renderização em tempo real utilizando a biblioteca **Three.js** e WebGL.  
* **Performance:** Manipulação de geometria e partículas no browser do Protheus, entregando resposta tátil ao usuário (orbit controls e zoom) sem depender do back-end para redesenho gráfico.  
* *(Código em fase de estruturação e portabilidade para o repositório)*

## **⚙️ Engenharia de Integração (Bridge ERP ⇄ Web)**

A grande complexidade deste projeto é a comunicação transparente entre o código legado (ADVPL/TL++) e o Front-end moderno, operando de forma encapsulada.

### **1\. Injeção de Estado no Runtime (Macros TOTVS)**

O código HTML atua como um *template engine*. Antes de ser renderizado, o Protheus injeta o contexto da sessão diretamente no script:

const advplVars \= {  
    user: "%%cNomeUsuario%%",           // Identificação do usuário logado  
    routine: "%%cNomeRotina%%",         // Rastreabilidade do Processo  
    company: "%%cNomeEmpresaProgresso%%",   
    database: "%%cDatabase%%"  
};

### **2\. Ponte de Comunicação Assíncrona (Bridge)**

Para que o servidor ADVPL atualize o front-end progressivamente sem dar "refresh" na página (o que destruiria as animações), a interface expõe uma API limpa no objeto global:

window.ProtheusBridge \= {  
    updateFacts: function(newDataArray) {  
        // Função chamada dinamicamente pelo back-end via execução de JS injetado (RunScript)  
        carouselAPI.renderFacts(newDataArray);   
    }  
};

## **💡 Impacto no Negócio**

Esta arquitetura tira o ERP dos anos 90 e o coloca no padrão visual das Web Apps modernas. Com componentes independentes, a equipe de TI ganha:

* **Redução de chamados de suporte** de usuários achando que o sistema "travou" durante rotinas pesadas.  
* **Isolamento de Responsabilidades:** O ADVPL foca apenas em regras de negócio e banco de dados; o HTML/CSS/JS cuida exclusivamente do processamento visual.  
* **Branding Interno:** Engajamento do colaborador ao consumir métricas corporativas durante o uso do sistema.

## **👨‍💻 Autor e Contato**

**Rafael Almeida Epifanio** *Profissional em transição estruturada para Engenharia de Software / Desenvolvimento ERP. Possuo sólida bagagem corporativa em automação, gestão de serviços de alta complexidade e análise de dados lógicos.*

* 💼 **LinkedIn:** [linkedin.com/in/rafael-almeida-epifanio](https://www.linkedin.com/in/rafael-almeida-epifanio)  
* 🎓 **Formação:** Tecnólogo em Análise e Desenvolvimento de Sistemas (UniFatecie).  
* 📧 **E-mail:** rafael.epifanio021@gmail.com

*"A maturidade corporativa transforma linhas de código em soluções que efetivamente resolvem dores de negócio."*
