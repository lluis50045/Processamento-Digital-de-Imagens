# Processamento-Digital-de-Imagens

# Low-Light Image Enhancement: Processamento Digital de Imagens 📸✨

Este repositório contém a implementação prática do projeto de **Processamento Digital de Imagens (PDI)**, desenvolvido no contexto do **Projeto ImpactLab** (Instituto de Computação). O foco central deste trabalho é a aplicação de algoritmos matemáticos e computacionais para o realce (*enhancement*) e a restauração de imagens digitais que sofrem com degradações severas de iluminação e baixo contraste.

## 🧠 O Problema da Iluminação Não Controlada e a Visão Computacional

Na captura de imagens no mundo real, fatores como ambientes não controlados, limitações de hardware e condições climáticas frequentemente resultam em fotografias subexpostas (escuras) ou com uma distribuição de histograma altamente concentrada. Esse déficit de luminosidade não apenas prejudica a percepção visual e a identificação de detalhes a olho nu, mas também compromete drasticamente o desempenho de sistemas automatizados de Visão Computacional, que dependem de extração de características fiáveis para tarefas de classificação, reconhecimento de padrões ou segmentação.

O objetivo principal deste projeto é mitigar esses artefatos visuais através de técnicas avançadas de realce. Em vez de simplesmente aumentar o brilho de forma linear — o que causaria saturação de píxeis e perda de informação nas áreas claras —, o projeto implementa abordagens matemáticas de remapeamento de intensidade e equalização para otimizar o contraste global e local da cena.

## 🛠️ Metodologia e Pipeline de Processamento

O código foi integralmente desenvolvido em **Python**, estruturado num ambiente interativo Jupyter Notebook, utilizando as bibliotecas padrão do ecossistema de processamento de matrizes e sinais (como NumPy, OpenCV e Matplotlib). 

As funções projetadas atuam diretamente sobre o domínio espacial da imagem, manipulando os píxeis para realizar:
1. **Análise de Histograma:** Avaliação da distribuição probabilística dos níveis de intensidade luminosa para diagnosticar o desequilíbrio de contraste.
2. **Transformações de Intensidade e Filtragem:** Aplicação de correções não-lineares (como Correção Gamma ou Transformação Logarítmica) para expandir a faixa dinâmica dos píxeis escuros sem degradar as regiões já corretamente iluminadas.
3. **Restauração de Detalhes:** Garantir que os detalhes finos da cena, outrora ocultos pela ausência de luz, se tornem visíveis e nítidos para análise posterior.

Este trabalho consolida os fundamentos matemáticos do processamento de sinais bidimensionais, demonstrando a capacidade de transformar dados brutos e sub-ótimos em informações visuais de alta qualidade.
