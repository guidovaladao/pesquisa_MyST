---
title: Relatório de Andamento
---

## Olá, Tiago!
Este é o site onde os resultados e o status das simulações são atualizados automaticamente em tempo real.

<div id="painel-simulacoes">
  <p>Carregando status das simulações no GISC...</p>
</div>

<script>
const GIST_URL = "https://api.github.com/gists/a45e291c4d0c01a3a9ee9de59a36f7a5";

async function atualizarTabela() {
  try {
    // O parâmetro ?t= evita que o navegador use cache antigo
    const resposta = await fetch(`${GIST_URL}?t=${Date.now()}`);
    const gist = await resposta.json();
    
    let linhasHTML = "";
    let ultimaAtualizacao = "";

    // Percorre todos os arquivos JSON dentro do Gist (ising, weiss, etc.)
    for (const [nomeArquivo, arquivo] of Object.entries(gist.files)) {
      if (!nomeArquivo.startsWith("status_") || !nomeArquivo.endsWith(".json")) continue;
      
      const dados = JSON.parse(arquivo.content);
      ultimaAtualizacao = dados.ultima_atualizacao;

      for (const [seed, info] of Object.entries(dados.simulacoes)) {
        let badgeEstado = "⚪ Aguardando";
        let detalhes = "-";

        if (info.status === "Rodando") {
          badgeEstado = "🟢 Rodando";
          detalhes = `${info.executavel} (${info.tempo_decorrido} | CPU: ${info.cpu})`;
        } else if (info.status === "Concluído") {
          badgeEstado = "✅ Concluído";
          detalhes = info.resultado;
        }

        linhasHTML += `
          <tr>
            <td>${dados.ilha}</td>
            <td><code>${seed}</code></td>
            <td>${dados.maquina}</td>
            <td>${badgeEstado}</td>
            <td>${detalhes}</td>
          </tr>
        `;
      }
    }

    document.getElementById("painel-simulacoes").innerHTML = `
      <table>
        <thead>
          <tr>
            <th style="text-align:left">Ilha (kt fixo)</th>
            <th style="text-align:left">Semente</th>
            <th style="text-align:left">Máquina / Servidor</th>
            <th style="text-align:left">Estado</th>
            <th style="text-align:left">Detalhes / Tempo</th>
          </tr>
        </thead>
        <tbody>
          ${linhasHTML}
        </tbody>
      </table>
      <p style="font-size: 0.9em; opacity: 0.8;">
        <em>Última sincronização automática: ${ultimaAtualizacao}</em>
      </p>
    `;
  } catch (erro) {
    document.getElementById("painel-simulacoes").innerHTML = 
      "<p>⚠️ Não foi possível carregar os dados em tempo real.</p>";
  }
}

// Carrega ao abrir a página e atualiza a cada 60 segundos
atualizarTabela();
setInterval(atualizarTabela, 60000);
</script>
