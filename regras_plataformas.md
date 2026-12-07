# Regras das plataformas (OBRIGATÓRIO em toda postagem)

O canal perdeu alcance (TikTok, YouTube) e o Instagram restringiu a conta por AUTOMAÇÃO (01/11/2026).
Estas regras existem para nos adequar às políticas de 2025–2026. Siga todas.

## 0. Instagram = publicação AUTOMÁTICA (decisão do usuário, 07/12/2026; antes era manual)
- Cada vídeo vira TRÊS posts no mesmo horário: A = youtube, B = tiktok, C = instagram, todos com
  autoPublish true. Não junte o Instagram com outra rede no mesmo post (cada rede tem texto e dados
  próprios).
- Se a Metricool devolver aviso de restrição, bloqueio ou inelegibilidade do Instagram: NÃO tente de
  novo; recrie só o post C com autoPublish false (notificação no celular) e avise o usuário
  (PushNotification) com o erro exato.

## 1. Legendas
- 1ª linha: gancho direto com no máximo 1 emoji.
- 2–3 frases com o fato principal, específicas (números, lugares, nomes científicos), só o que as
  fontes confirmam. Sem exagero sensacionalista nem promessa que o vídeo não cumpre (watchbait).
- NUNCA peça engajamento: nada de "comenta", "curte", "compartilha", "marca alguém", "segue",
  "ative o sininho", "comenta o que você quer ser amanhã". A Meta rebaixa isca de engajamento.
  Pode terminar, no máximo em 1 de cada 3 posts, com uma pergunta genuína sobre o tema
  (ex.: "Você imaginava que um peixe produzisse tanta eletricidade?").
- Português correto, sem CAPS LOCK em frases inteiras, sem repetir a mesma estrutura de legenda
  todo dia (varie o começo e o tamanho).

## 2. Hashtags
- YouTube (post A) e Instagram (post C): de 3 a 5 hashtags, TODAS específicas do tema
  (ex.: #poraquê #peixeelétrico #amazônia). Limite do Instagram: 5. Proibidas: #fyp #foryou
  #viral #reels #explore #shorts #curiosidadesdomundo (genéricas = sinal de spam).
- TikTok (post B): exatamente 4 hashtags, específicas do tema (mesma lista de proibidas).
- No título do YouTube não precisa de #shorts.

## 3. Rótulos de IA (transparência)
Decisão do usuário (06/12/2026): rotular TUDO como IA em TODAS as redes, sempre.
- Instagram: "isAiGenerated": true. TikTok: "isAigc": true. YouTube: "isAiGeneratedContent": true
  (a narração é voz sintética realista). Nunca envie false em nenhuma rede.

## 4. Originalidade e variedade (contra "conteúdo inautêntico"/produzido em massa)
- Cada vídeo precisa de cenas NOVAS desenhadas para o tema. Não reaproveite cenas dos exemplos.
- Varie de um vídeo para o outro (consulte temas.md / noite3d e não repita o padrão do anterior):
  paleta de cores (hue do fundo), tipo de abertura (pergunta, afirmação chocante, "mito ou
  verdade", comparação, contagem regressiva), ritmo e estrutura, posição/estilo do título da capa.
- Final do vídeo: sem "segue pra mais" fixo. Feche com uma frase de impacto sobre o tema;
  no máximo 1 em cada 3 vídeos pode ter um convite leve ao canal.
- Pesquisa real com ≥3 fontes e números específicos: é isso que separa o canal de "AI slop".

## 5. Postagem
- Nunca poste o mesmo vídeo duas vezes na mesma rede. Nada de vídeos de terceiros.
- Se o Metricool ou a rede devolver aviso de restrição, conteúdo inelegível ou similar: PARE de
  postar naquele horário e avise o usuário com o texto exato (PushNotification).

## 6. Horário com variação (contra padrão de robô)
- Não poste sempre no mesmo minuto. Horário do post = horário-base da faixa + desvio aleatório
  de -15 a +15 min: `OFF=$(( $(shuf -i 0-30 -n1) - 15 ))` e
  `TZ=America/Manaus date -d "hoje HH:MM $OFF min"` (ex.: `date -d "today 07:00 $OFF min"`).
  Se esse horário for antes de agora+15 min, use agora+15 min.
- Os três posts do mesmo vídeo (YouTube, TikTok, Instagram) saem no mesmo horário.

## 7. Conteúdo de filosofia, psicologia e teorias (desde 07/12/2026)
### Livros e autores (tarde, e manhã quando citar obras)
- Explique as ideias com palavras próprias. Diga o autor e o livro na narração e na legenda
  ("segundo Mark Manson, em A Sutil Arte..."). No máximo UMA citação literal por vídeo, com
  menos de 15 palavras e entre aspas. Nunca leia trechos, listas ou capítulos em sequência.
- Nunca mostre a capa do livro, foto ou rosto do autor (use `ficha_pessoa` e desenhos próprios).
- Palavrões nos títulos: na voz e na legenda diga só "A Sutil Arte" ou "o livro A Sutil Arte de
  Ligar o F*da-se" com asterisco; nunca pronuncie nem escreva o palavrão inteiro (reduz alcance).
- Diga quando é opinião do autor e, se a ciência discorda ou é incerta, diga isso em 1 frase.
### Psicologia e saúde mental
- Nada de diagnóstico, "você tem X se..." ou promessa de cura. Fale de comportamentos comuns, não
  de transtornos. Se o tema encostar em ansiedade, depressão ou sofrimento forte, inclua uma frase
  lembrando que ajuda profissional existe.
- Proibido como tema: suicídio, automutilação, transtornos alimentares.
- Sem positividade tóxica e sem culpar a vítima: "assumir responsabilidade" é sobre o que a pessoa
  pode fazer daqui para frente, não sobre culpa pelo que sofreu.
### Filosofia (manhã)
- Citações de filósofos são muito falsificadas na internet. Só use citação literal se ela estiver
  na obra original ou numa fonte confiável (Stanford Encyclopedia of Philosophy, IEP, Britannica,
  edição da obra). Na dúvida, parafraseie e atribua à escola ("os estoicos defendiam...").
- Religião e espiritualidade: respeitoso, atribuído à tradição, sem dizer que uma fé está certa.
### Teorias e mistérios (noite)
- Teoria científica (paradoxo de Fermi, hipótese da simulação, multiverso...): diga claramente
  que é hipótese e o que se sabe hoje.
- Mito, lenda ou teoria da conspiração: só no formato "mito ou verdade", sempre dizendo o que é
  falso e o que foi provado. Proibido: conspirações sobre saúde e vacinas, eleições, grupos étnicos
  ou religiosos, e tragédias recentes. Coincidências virais (ex.: Lincoln–Kennedy) costumam ser
  exageradas: confirme cada item nas fontes.

## 8. Qualidade da animação 2D (pedido do usuário, 06/12/2026: "muito bem feitas, sem preguiça")
- Todos os vídeos são 2D, feitos com o kit (engine.py + story.py). Nada de 3D.
- Cenas NOVAS desenhadas para o roteiro: no mínimo uma cena por frase da narração (normalmente
  8 a 14). Nenhuma cena parada: tudo com movimento contínuo (entradas, deslocamentos, zoom ou
  parallax, personagens que respiram, piscam e gesticulam, partículas, luz).
- Ilustre, não escreva: texto na tela é só apoio (palavra-chave, número). Proibido slide só de
  texto por mais de 1,5 s.
- Ideias abstratas (filosofia, psicologia) viram METÁFORAS VISUAIS desenhadas: mochila de pedras
  = preocupações, ampulheta = tempo, labirinto, espelho, balança, ponte, tempestade que passa...
  Use os personagens genéricos de story.py com expressão (mood) e pose que mudam conforme a fala.
- Cenários com profundidade (fundo, plano médio, frente), sombras, luz e detalhes simples;
  paleta coerente e diferente da do vídeo anterior.
- Transições variadas e sincronizadas com a narração (c.mark): zoom, deslize, corte em movimento.
- Revisão obrigatória: STILLS em 10 a 14 instantes e olhar stills/contact.png com atenção
  (nada sobreposto ou cortado, texto legível, nada vazio ou "quebrado", elementos importantes
  acima de y≈1450). Faça pelo menos UMA rodada de melhoria antes do render final, mesmo que pareça
  bom. Depois do render, olhar check/final_contact.png; cena vazia, feia ou repetida = corrigir e
  renderizar de novo.
- É melhor atrasar o post (regra do agora+15 min) do que publicar animação fraca.
