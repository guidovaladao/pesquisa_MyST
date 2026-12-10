---
title: Relatório de Andamento
---

## Olá, Tiago!
Este é o painel onde o andamento das simulações no cluster é atualizado automaticamente em tempo real.

<iframe width="100%" height="380" frameborder="0" srcdoc='
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <style>
    body { font-family: system-ui, -apple-system, sans-serif; margin: 0; padding: 4px; color: #e5e7eb; background: transparent; }
    table { width: 100%; border-collapse: collapse; font-size: 14px; }
    th, td { text-align: left; padding: 10px 12px; border-bottom: 1px solid rgba(255, 255, 255, 0.15); }
    th { font-weight: 600; border-bottom: 2px solid rgba(255, 255, 255, 0.25); }
    code { background: rgba(255, 255, 255, 0.1); padding: 2px 6px; border-radius: 4px; font-size: 13px; }
    .rodape { font-size: 12px; opacity: 0.7; margin-top: 10px; }
  </style>
</head>
<body>
  <div id="painel-simulacoes"><em>Carregando status das simulações no GISC...</em></div>
  <script>
    const GIST_ID = "a45e291c4d0c01a3a9ee9de59a36f7a5";
    const GIST_URL = "https://api.github.com/gists/" + GIST_ID;
    async function atualizarTabela() {
      const container = document.getElementById("painel-simulacoes");
      try {
        const resposta = await fetch(GIST_URL + "?t=" + Date.now());
        const gist = await resposta.json();
        let linhasHTML = "";
        let atualizacoes = [];
        const arquivos = Object.keys(gist.files).sort();
        for (const nomeArquivo of arquivos) {
          if (!nomeArquivo.startsWith("status_") || !nomeArquivo.endsWith(".json")) continue;
          const dados = JSON.parse(gist.files[nomeArquivo].content);
          atualizacoes.push(dados.maquina + ": " + dados.ultima_atualizacao);
          const seedsOrdenadas = Object.keys(dados.simulacoes).sort((a, b) => parseInt(a) - parseInt(b));
          for (const seed of seedsOrdenadas) {
            const info = dados.simulacoes[seed];
            let badgeEstado = "⚪ Aguardando";
            let detalhes = "-";
            if (info.status === "Rodando") {
              badgeEstado = "🟢 Rodando";
              detalhes = `<code>${info.executavel}</code> &bull; Tempo: ${info.tempo_decorrido} &bull; CPU: ${info.cpu}`;
            } else if (info.status === "Concluído") {
              badgeEstado = "✅ Concluído";
              detalhes = info.resultado;
            }
            linhasHTML += `<tr><td>${dados.ilha}</td><td><code>${seed}</code></td><td>${dados.maquina}</td><td>${badgeEstado}</td><td>${detalhes}</td></tr>`;
          }
        }
        if (!linhasHTML) {
          container.innerHTML = "<p>Nenhuma simulação ativa ou concluída encontrada no momento.</p>";
          return;
        }
        container.innerHTML = `<table><thead><tr><th>Ilha (kt fixo)</th><th>Semente</th><th>Máquina / Servidor</th><th>Estado</th><th>Detalhes / Tempo</th></tr></thead><tbody>${linhasHTML}</tbody></table><div class="rodape">Última sincronização: ${atualizacoes.join(" | ")}</div>`;
      } catch (erro) {
        container.innerHTML = "<p>⚠️ Erro ao carregar os dados em tempo real do GitHub.</p>";
      }
    }
    atualizarTabela();
    setInterval(atualizarTabela, 60000);
  </script>
</body>
</html>
'></iframe>
