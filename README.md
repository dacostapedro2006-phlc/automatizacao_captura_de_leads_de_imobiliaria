# automatizacao_captura_de_leads_de_imobiliaria
Script para coletar leads automaticamente e gerar relatórios em CSV.

# 🏠 Lead Captura Automática – Imobiliária

Este projeto é um **script em JavaScript** que realiza a **captura automática de leads em plataformas de imobiliárias**, simulando a navegação de um operador e coletando informações de contato diretamente da interface.

Ele adiciona um **botão flutuante** na tela para **iniciar ou parar a captura**, além de exportar os dados coletados em **formato CSV** para facilitar a análise posterior.

---

## ⚙️ Funcionalidades

* 📌 Botão flutuante para **iniciar/parar** a captura em qualquer momento
* 📥 Coleta automática de **nome** e **telefone** de cada lead
* 📝 Evita duplicação de contatos já salvos
* 📊 Exporta todos os leads em **CSV** com apenas um clique
* 🔄 Simula fluxo de navegação:

  * Marca "Não" para o lead atual
  * Seleciona feedback aleatório
  * Avança para o próximo contato
* ⏱️ Configurado com delays para respeitar carregamentos da página

---

## 🚀 Como Usar

1. Abra a plataforma imobiliária no navegador.
2. Cole o código no **console do navegador** (F12 → Aba *Console*).
3. Um botão verde aparecerá no canto inferior direito.
4. Clique em **▶️ Iniciar Captura** para começar.
5. Clique em **⏹️ Parar** para encerrar a captura e baixar os leads em CSV.

---

## 📂 Estrutura do Código

* `delay()` → controla pausas entre interações
* `baixarCSV()` → gera e baixa o arquivo com os leads capturados
* `btn` → cria o botão flutuante de controle
* Loop principal → coleta dados, aplica feedback e avança para o próximo lead

---

## 📌 Observações

* Este script foi desenvolvido para **uso em testes, aprendizado e automação de processos internos**.
* A estrutura de seletores (`.profile-info`, `#btnRealizadaNao`, etc.) pode variar de acordo com a plataforma utilizada, sendo necessário ajustar para cada sistema.
* Recomendado rodar em ambiente controlado antes de uso em produção.

---

## 📜 Licença

Este projeto é open-source e pode ser adaptado e melhorado livremente.
    
    // == Lead Captura Automática com Botão Flutuante ==
    (function () {
      let ativo = false;
      let leadsCapturados = 0;
      let leads = [];
    
      const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));
    
      const baixarCSV = (dados) => {
        const csvContent = "data:text/csv;charset=utf-8," +
          "Nome,Telefone\n" +
          dados.map(lead => `${lead.nome},${lead.telefone}`).join("\n");
    
        const encodedUri = encodeURI(csvContent);
        const link = document.createElement("a");
        link.setAttribute("href", encodedUri);
        link.setAttribute("download", "leads_capturados.csv");
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
      };
    
      const btn = document.createElement('button');
      btn.textContent = '▶️ Iniciar Captura';
      btn.setAttribute('aria-hidden', 'false');
      Object.assign(btn.style, {
        position: 'fixed',
        bottom: '20px',
        right: '20px',
        zIndex: 9999,
        padding: '10px 20px',
        background: '#28a745',
        color: 'white',
        border: 'none',
        borderRadius: '10px',
        fontWeight: 'bold',
        cursor: 'pointer',
        boxShadow: '0 2px 5px rgba(0,0,0,0.3)'
      });
    
      document.body.appendChild(btn);
    
      btn.onclick = async () => {
        ativo = !ativo;
    
        if (!ativo) {
          btn.textContent = '▶️ Iniciar Captura';
          if (leads.length > 0) baixarCSV(leads);
          return;
        }
    
        btn.textContent = `⏹️ Parar (Leads: ${leadsCapturados})`;
    
        while (ativo) {
          try {
            console.log('🔄 Novo ciclo iniciando');
    
            let divInfo = null;
            let tentativas = 0;
            while (tentativas < 50 && !(divInfo = document.querySelector('.profile-info'))) {
              await delay(200);
              tentativas++;
            }
    
            await delay(5000); // Aguarda carregamento completo
    
            const nomeEl = document.querySelector(".profile-info h4");
            const telefoneEl = document.querySelector("a[href^='tel']");
    
            const nome = nomeEl?.textContent.trim() || 'Desconhecido';
            const telefone = telefoneEl?.textContent.trim() || 'Desconhecido';
    
            const leadDuplicado = leads.some(lead => lead.nome === nome && lead.telefone === telefone);
    
            if ((nome !== 'Desconhecido' || telefone !== 'Desconhecido') && !leadDuplicado) {
              leads.push({ nome, telefone });
              leadsCapturados++;
              btn.textContent = `⏹️ Parar (Leads: ${leadsCapturados})`;
              console.log(`📝 Lead capturado: ${nome} - ${telefone}`);
            } else if (leadDuplicado) {
              console.warn('⚠️ Lead já capturado anteriormente');
            } else {
              console.warn('⚠️ Nome ou telefone não encontrados');
            }
    
            // Clica no botão "Não"
            const btnNao = document.querySelector('#btnRealizadaNao');
            if (btnNao) {
              btnNao.click();
              console.log('👎 Clique em "Não" realizado');
              await delay(1000);
    
              // Seleciona feedback aleatório
              const opcoesFeedback = ['241', '204', '325', '242', '203', '243', '206', '240'];
              const opcaoSelecionada = opcoesFeedback[Math.floor(Math.random() * opcoesFeedback.length)];
    
              const select = document.querySelector('#ctl00_ContentPlaceHolder1_ddlFeedback');
              if (select) {
                select.value = opcaoSelecionada;
                select.dispatchEvent(new Event('change', { bubbles: true }));
                console.log(`📋 Feedback selecionado: ${opcaoSelecionada}`);
              }
    
              await delay(1000);
    
              const btnContinuar = document.querySelector('#ctl00_ContentPlaceHolder1_lnkFeedback');
              if (btnContinuar) {
                btnContinuar.click();
                console.log('➡️ Continuar após feedback');
              }
    
              await delay(1000);
            }
    
            // Clica em "Próximo"
            const capturar = document.querySelector('#ctl00_ContentPlaceHolder1_lnkProximo');
            if (capturar) {
              capturar.click();
              console.log('📥 Novo lead solicitado');
            }
    
            await delay(1000);
    
          } catch (err) {
            console.error('❌ Erro no ciclo:', err);
          }
        }
    
        console.log('🛑 Captura encerrada. Total de leads:', leadsCapturados);
      };
    })();

