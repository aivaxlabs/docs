---
{title: "Como a IA vê, ouve e lê",linkTitle: "#6 Multimodalidade",description: "Um cliente envia uma foto de um bolo, uma mensagem de áudio e um arquivo. O Pipi mostra modelos que entendem mídia diretamente, e como o AIVAX transforma mídia em texto para modelos que só leem.",weight: 60,duration: 5,objectives: [Defina um modelo multimodal.,"Reconheça que nem todos os modelos aceitam imagens, áudio ou arquivos.",Explain how preprocessing turns media into a text description.],sourceHash: 6345afbd5f564e71}
---

O cérebro da série só lê texto. Pequenos bilhetes passam facilmente, mas os clientes também enviam fotos e mensagens de voz, e essas não cabem na fenda.

{{< video src="https://public.aivax.net/file/aivax-public/learn/pipi/06-multimodal.mp4" poster="https://public.aivax.net/file/aivax-public/learn/pipi/06-multimodal.webp" title="AIVAX Learn #6 — Como a IA vê, ouve e lê" lang="pt-BR" caption="Episódio 6 · 1 minuto e 13 segundos" >}}

## O que o vídeo mostra

Alguns modelos são **multimodais**: eles veem imagens, ouvem áudio e leem arquivos. No vídeo, cada tipo de conteúdo tem sua própria pequena entrada no pote. Um cliente envia uma foto de um bolo, e o cérebro analisa de perto: bolo de cenoura com cobertura de chocolate.

Mas nem todo modelo consegue ver. Alguns só leem texto. Para esses, a AIVAX usa uma máquina tradutora: ela olha para a mídia primeiro e imprime um bilhete descrevendo-a. O bilhete passa pela fenda de texto, e o cérebro entende da mesma forma. Essa etapa é chamada de **pré-processamento**.

{{< tabs >}}
{{< tab title="Modelo multimodal" >}}
{{< flow "Foto | Modelo multimodal | Resposta" >}}

O modelo recebe a imagem original. Melhor quando detalhes visuais finos são importantes e o modelo escolhido suporta esse tipo de mídia.
{{< /tab >}}
{{< tab title="Pré-processamento" >}}
{{< flow "Foto | Descrição escrita pela AIVAX | Modelo apenas de texto | Resposta" >}}

O modelo principal recebe uma descrição textual em vez da imagem. Útil para modelos apenas de texto, ou para manter um único modelo para todos os canais, independentemente do que os clientes enviem.
{{< /tab >}}
{{< /tabs >}}

## Escolhendo entre eles

O pré-processamento adiciona uma etapa, então ele adiciona algum custo e tempo de espera, e uma descrição pode omitir detalhes que a mídia original tinha. Enviar a mídia diretamente evita isso, mas limita você aos modelos que a aceitam. Muitas equipes começam com pré-processamento para áudio e documentos e enviam imagens diretamente quando o modelo as suporta.

## Aprofunde-se

- Em Learn: [Multimodalidade: imagens, áudio, documentos, vídeo](../models/multimodality.md) e [Famílias de modelos e como escolher](../models/model-families-and-choosing.md).
- Na Documentação: [Inferência](../../docs/inference/chat-completions/concepts.md) explica como enviar mídia em uma solicitação e como o resolvedor multimodal substitui a mídia por uma descrição. [Pré-processamento multimodal](../../docs/inference/chat-completions/multimodal-pre-processing.md) explica como configurar isso. [Descrições de mídia](../../docs/data-processing/media-descriptions.md) e [Transcrições de áudio](../../docs/generations/audio-transcriptions.md) estão disponíveis como ferramentas independentes.

O último episódio leva o mesmo cérebro ao site, WhatsApp e Telegram.

{{< quiz options="Não pode ser usado com fotos de forma alguma | A AIVAX pode descrever a foto como texto primeiro, e o modelo lê a descrição | O cliente deve descrever a foto com palavras" answer="2" explanation="O pré-processamento escreve uma descrição textual da mídia, então um modelo apenas de texto ainda pode entendê-la." >}}
Seu modelo escolhido só lê texto, e um cliente envia uma foto. O que o vídeo mostra?
{{< /quiz >}}
