# **🏢 Módulo 01: Sistemas ERP & Web Components**



Projetos de integração web, componentes para TOTVS Protheus (ADVPL/TL++) e interfaces utilizando HTML/CSS/JS e Three.js.



## **📌 Sobre o Projeto**



Este repositório faz parte do meu portfólio de transição para a área de Desenvolvimento de Software. O objetivo aqui é demonstrar a criação de interfaces web responsivas para o ecossistema ERP.



**O Problema:** Rotinas de processamento pesado no Protheus (como fechamentos e recálculos) muitas vezes deixam o usuário sem um feedback visual claro sobre o progresso da operação.



**A Solução:** Desenvolvimento de componentes (widgets) que rodam no navegador embutido do Protheus (T-WebEngine). Eles exibem o status do processamento em tempo real, melhorando a experiência do usuário durante o tempo de espera.



> 🛡️ **Nota sobre os dados:** Para respeitar a LGPD e acordos de confidencialidade (NDA) de projetos reais em que atuei, os códigos originais foram sanitizados. Nomes de empresas e dados sensíveis foram substituídos pela marca fictícia **NEXUS**.



## **🧩 Componentes Desenvolvidos**



### **1\. ☕ Nexus Coffee (Widget Indústria Alimentícia)**



Interface de espera tematizada para agronegócio e manufatura.



* **Técnica:** Substituição de imagens em Base64 por carregamento via CDN para reduzir o peso do arquivo. Controle de transição e opacidade via CSS e JavaScript Vanilla.  

* **Arquivo:** [custom.libCAFE.HTMLprogress.html](http://docs.google.com/custom.libCAFE.HTMLprogress.html)



### **2\. ⚓ Nexus Maritime (Widget Offshore / Navegação)**



Tela de progresso com animações vetoriais, focada em operações logísticas.



* **Técnica:** Uso de SVG in-line estruturado em camadas. Animações construídas 100% com CSS (@keyframes) para não sobrecarregar o processamento da máquina cliente.  

* **Arquivo:** [custom.libMARITIME.HTMLprogress.html](http://docs.google.com/custom.libMARITIME.HTMLprogress.html)



### **3\. 🌪️ Nexus Analytics (Simulação 3D)**



*Status: Em estruturação e portabilidade para o repositório.*



* **Objetivo:** Representação visual de dados para painéis do ERP.  

* **Técnica:** Renderização gráfica no navegador utilizando a biblioteca **Three.js**.



## **⚙️ Integração com o ERP (AdvPL/TL++)**



Os componentes front-end são alimentados pelo backend do ERP em tempo de execução:



**1\. Injeção de Variáveis (Macros):** O Protheus substitui as macros dentro do código HTML antes de renderizar a tela.



const advplVars \= {  

    user: "%%cNomeUsuario%%",           // Usuário logado  

    routine: "%%cNomeRotina%%",         // Nome do Processo  

    company: "%%cNomeEmpresaProgresso%%",   

    database: "%%cDatabase%%"  

};



**2\. Ponte de Comunicação JavaScript:** Uma função global é exposta para que o código AdvPL atualize a interface assincronamente (sem precisar recarregar a página inteira).



window.ProtheusBridge \= {  

    updateFacts: function(newDataArray) {  

        carouselAPI.renderFacts(newDataArray);   

    }  

};



## **👨‍💻 Autor**



**Rafael Almeida Epifanio** Estudante de Análise e Desenvolvimento de Sistemas (UniFatecie), em transição de carreira para a área de Engenharia/Desenvolvimento de Software. Possuo base técnica prévia em eletrônica, automação e experiência em gestão de serviços e suporte a clientes.



* 💼 **LinkedIn:** [linkedin.com/in/rafael-almeida-epifanio](https://www.linkedin.com/in/rafael-almeida-epifanio)  

* 📧 **E-mail:** rafael.epifanio021@gmail.com 

