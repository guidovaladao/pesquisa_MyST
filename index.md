---
title: Relatório de Andamento
---

## Olá, Tiago!
Este é o painel onde o andamento das simulações no cluster é atualizado automaticamente em tempo real.

---
title: Relatório de Andamento
---

## Olá, Tiago!
Este é o painel onde o andamento das simulações no cluster é atualizado automaticamente em tempo real.

```{raw} html
<div id="painel-simulacoes"><p><em>Carregando status das simulações no GISC...</em></p></div>
<img src="x" style="display:none;" onerror="(function(){const GIST_ID='a45e291c4d0c01a3a9ee9de59a36f7a5';const GIST_URL='[https://api.github.com/gists/'+GIST_ID;async](https://api.github.com/gists/'+GIST_ID;async) function atualizarTabela(){const container=document.getElementById('painel-simulacoes');if(!container)return;try{const resposta=await fetch(GIST_URL+'?t='+Date.now());const gist=await resposta.json();let linhasHTML='';let atualizacoes=[];const arquivos=Object.keys(gist.files).sort();for(const nomeArquivo of arquivos){if(!nomeArquivo.startsWith('status_')||!nomeArquivo.endsWith('.json'))continue;const dados=JSON.parse(gist.files[nomeArquivo].content);atualizacoes.push(dados.maquina+': '+dados.ultima_atualizacao);const seedsOrdenadas=Object.keys(dados.simulacoes).sort((a,b)=>parseInt(a)-parseInt(b));for(const seed of seedsOrdenadas){const info=dados.simulacoes[seed];let badgeEstado='⚪ Aguardando';let detalhes='-';if(info.status==='Rodando'){badgeEstado='🟢 Rodando';detalhes='<code>'+info.executavel+'</code> &bull; Tempo: '+info.tempo_decorrido+' &bull; CPU: '+info.cpu;}else if(info.status==='Concluído'){badgeEstado='✅ Concluído';detalhes=info.resultado;}linhasHTML+='<tr><td>'+dados.ilha+'</td><td><code>'+seed+'</code></td><td>'+dados.maquina+'</td><td>'+badgeEstado+'</td><td>'+detalhes+'</td></tr>';}}if(!linhasHTML){container.innerHTML='<p>Nenhuma simulação ativa ou concluída encontrada no momento.</p>';return;}container.innerHTML='<table style=\'width:100%;border-collapse:collapse;\'><thead><tr><th style=\'text-align:left;\'>Ilha (kt fixo)</th><th style=\'text-align:left;\'>Semente</th><th style=\'text-align:left;\'>Máquina / Servidor</th><th style=\'text-align:left;\'>Estado</th><th style=\'text-align:left;\'>Detalhes / Tempo</th></tr></thead><tbody>'+linhasHTML+'</tbody></table><p style=\'font-size:0.85em;opacity:0.75;margin-top:10px;\'><em>Última sincronização: '+atualizacoes.join(' | ')+'</em></p>';}catch(erro){container.innerHTML='<p>⚠️ Erro ao carregar os dados em tempo real do GitHub.</p>';}}atualizarTabela();setInterval(atualizarTabela,60000);})();">

<img src="x" style="display:none;" onerror="
(function() {
  const GIST_ID = 'a45e291c4d0c01a3a9ee9de59a36f7a5';
  const GIST_URL = 'https://api.github.com/gists/' + GIST_ID;

  async function atualizarTabela() {
    const container = document.getElementById('painel-simulacoes');
    if (!container) return;

    try {
      const resposta = await fetch(GIST_URL + '?t=' + Date.now());
      const gist = await resposta.json();

      let linhasHTML = '';
      let atualizacoes = [];

      const arquivos = Object.keys(gist.files).sort();

      for (const nomeArquivo of arquivos) {
        if (!nomeArquivo.startsWith('status_') || !nomeArquivo.endsWith('.json')) continue;

        const dados = JSON.parse(gist.files[nomeArquivo].content);
        atualizacoes.push(dados.maquina + ': ' + dados.ultima_atualizacao);

        const seedsOrdenadas = Object.keys(dados.simulacoes).sort((a, b) => {
          return parseInt(a) - parseInt(b);
        });

        for (const seed of seedsOrdenadas) {
          const info = dados.simulacoes[seed];
          let badgeEstado = '⚪ Aguardando';
          let detalhes = '-';

          if (info.status === 'Rodando') {
            badgeEstado = '🟢 Rodando';
            detalhes = '<code>' + info.executavel + '</code> &bull; Tempo: ' + info.tempo_decorrido + ' &bull; CPU: ' + info.cpu;
          } else if (info.status === 'Concluído') {
            badgeEstado = '✅ Concluído';
            detalhes = info.resultado;
          }

          linhasHTML += '<tr>' +
            '<td>' + dados.ilha + '</td>' +
            '<td><code>' + seed + '</code></td>' +
            '<td>' + dados.maquina + '</td>' +
            '<td>' + badgeEstado + '</td>' +
            '<td>' + detalhes + '</td>' +
          '</tr>';
        }
      }

      if (!linhasHTML) {
        container.innerHTML = '<p>Nenhuma simulação ativa ou concluída encontrada no momento.</p>';
        return;
      }

      container.innerHTML =
        '<table style=\'width:100%; border-collapse: collapse;\'>' +
          '<thead>' +
            '<tr>' +
              '<th style=\'text-align:left;\'>Ilha (kt fixo)</th>' +
              '<th style=\'text-align:left;\'>Semente</th>' +
              '<th style=\'text-align:left;\'>Máquina / Servidor</th>' +
              '<th style=\'text-align:left;\'>Estado</th>' +
              '<th style=\'text-align:left;\'>Detalhes / Tempo</th>' +
            '</tr>' +
          '</thead>' +
          '<tbody>' + linhasHTML + '</tbody>' +
        '</table>' +
        '<p style=\'font-size: 0.85em; opacity: 0.75; margin-top: 10px;\'>' +
          '<em>Última sincronização: ' + atualizacoes.join(' | ') + '</em>' +
        '</p>';
    } catch (erro) {
      container.innerHTML = '<p>⚠️ Erro ao carregar os dados em tempo real do GitHub.</p>';
    }
  }

  atualizarTabela();
  setInterval(atualizarTabela, 60000);
})();
">
