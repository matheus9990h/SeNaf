# SeNaf — Survival Horror em Realidade Virtual

![Unity](https://img.shields.io/badge/Unity-6-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![VR](https://img.shields.io/badge/Google_Cardboard-VR-4285F4?style=for-the-badge)

> Um turno noturno, uma fábrica abandonada e máquinas que não deveriam mais estar funcionando.

## Sobre o Projeto

**SeNaf** é um jogo de terror e sobrevivência em Realidade Virtual (VR), desenvolvido como projeto acadêmico utilizando a **Unity 6**, a linguagem **C#** e o **Google Cardboard XR Plugin**, com foco em dispositivos Android.

Inspirado na proposta de *Five Nights at Freddy's*, o jogo transporta o jogador para uma antiga fábrica abandonada, onde ele assume o papel de um segurança responsável por monitorar as instalações durante o período noturno.

O que inicialmente parece ser um trabalho simples se transforma em uma experiência de tensão e sobrevivência. Máquinas que deveriam estar desativadas continuam circulando pelos corredores, enquanto os sistemas de segurança apresentam limitações que exigem atenção constante.

O objetivo é sobreviver das **12 AM às 6 AM**, administrando os recursos disponíveis e evitando os perigos presentes na fábrica.

## Proposta e Objetivos

O projeto foi desenvolvido com o propósito de explorar a aplicação da Realidade Virtual em jogos de terror, utilizando tecnologias acessíveis e recursos de interação imersiva.

A proposta busca demonstrar como a combinação entre ambiente tridimensional, movimentação da cabeça, áudio e mecânicas de sobrevivência pode proporcionar uma experiência envolvente mesmo em dispositivos móveis.

Entre os principais objetivos estão:

- Desenvolver uma experiência de terror em primeira pessoa utilizando VR.
- Implementar interações por direcionamento do olhar.
- Criar comportamentos automatizados para inimigos.
- Trabalhar com gerenciamento de recursos e tomada de decisões.
- Explorar iluminação e efeitos sonoros para construir uma atmosfera de suspense.
- Adaptar a experiência às limitações e características da Realidade Virtual mobile.

## Ambientação

O cenário principal é uma fábrica abandonada, composta por corredores, depósitos, salas de manutenção, áreas industriais e um escritório de segurança.

O ambiente combina elementos de instalações industriais antigas com uma atmosfera de abandono, utilizando iluminação reduzida, equipamentos deteriorados e espaços pouco movimentados.

O escritório funciona como o principal ponto de observação e defesa do jogador. A partir dele, é possível acompanhar diferentes regiões da fábrica, verificar possíveis ameaças e utilizar os mecanismos de proteção disponíveis.

A ambientação sonora também desempenha um papel importante, incluindo ruídos de máquinas, efeitos ambientais e gravações telefônicas que apresentam informações sobre as instalações e seus acontecimentos.

## Jogabilidade

A experiência é dividida em **cinco noites**, com dificuldade progressiva.

Durante cada turno, o jogador precisa permanecer no escritório e sobreviver até as 6 AM, utilizando os sistemas de segurança de maneira estratégica.

### Principais Mecânicas

**Monitoramento por câmeras**

O jogador pode alternar entre diferentes câmeras de segurança para acompanhar a movimentação dos animatrônicos e identificar possíveis ameaças.

**Portas e iluminação**

As portas oferecem proteção contra os inimigos, enquanto as luzes permitem verificar sua presença nas proximidades do escritório.

**Gerenciamento de energia**

Os equipamentos de segurança consomem uma quantidade limitada de energia. Seu uso excessivo pode provocar um apagão, deixando o jogador vulnerável.

**Inteligência artificial**

Os animatrônicos possuem rotas e comportamentos próprios, com movimentações e probabilidades de avanço que variam conforme a dificuldade da noite.

**Progressão de noites**

Cada noite apresenta novos desafios, com o aumento gradual da atividade dos inimigos e a introdução de novas ameaças.

**Interação em Realidade Virtual**

O jogador utiliza os movimentos da cabeça para observar o ambiente e interagir com os controles, utilizando o sistema de apontamento do Google Cardboard.

## Animatrônicos

A fábrica abriga quatro animatrônicos que representam as principais ameaças durante os turnos.

| Animatrônico | Característica |
|---|---|
| **Toru** | Um dos primeiros inimigos encontrados, movimentando-se pelas instalações em direção ao escritório. |
| **Guari** | Percorre os ambientes da fábrica e ameaça o jogador pelas entradas do escritório. |
| **Katy** | Animatrônico com aparência felina, associado às áreas de armazenamento e aos corredores. |
| **Fabitt** | Ameaça introduzida nas noites avançadas, utilizando o sistema de ventilação e os dutos da fábrica. |

Cada animatrônico exige atenção aos sistemas de monitoramento e uma resposta adequada do jogador para evitar o ataque.

## Tecnologias Utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Unity 6** | Desenvolvimento do jogo, cenas e ambiente tridimensional. |
| **C#** | Programação das mecânicas e dos sistemas de jogo. |
| **Google Cardboard XR Plugin** | Integração da experiência de Realidade Virtual. |
| **Android** | Plataforma de execução do jogo. |
| **TextMeshPro** | Desenvolvimento dos elementos textuais da interface. |
| **Audacity** | Gravação e edição dos telefonemas e recursos de áudio. |

## Desenvolvimento

O SeNaf foi desenvolvido a partir de uma proposta de jogo de terror adaptada à Realidade Virtual mobile.

Durante o desenvolvimento, foram trabalhados sistemas de movimentação e interação em VR, gerenciamento de energia, inteligência artificial, monitoramento por câmeras, transições entre noites e condições de vitória e derrota.

Um dos principais desafios foi adaptar mecânicas tradicionalmente utilizadas em jogos de computador para uma experiência controlada pelos movimentos da cabeça.

Também foram realizados ajustes na iluminação, no desempenho gráfico e na organização das interações para tornar o jogo funcional em dispositivos Android compatíveis com o Google Cardboard.

## Plataforma e Controles

O jogo foi desenvolvido para dispositivos **Android**, utilizando um visualizador de Realidade Virtual compatível com o Google Cardboard.

A experiência é realizada em primeira pessoa, com o jogador permanecendo em uma posição fixa dentro do escritório.

As interações são feitas por meio do direcionamento do olhar e dos mecanismos de acionamento disponíveis no sistema VR.

## Considerações Finais

O SeNaf reúne conceitos de desenvolvimento de jogos, programação orientada a objetos, inteligência artificial e Realidade Virtual em uma experiência de terror e sobrevivência.

Além da criação de um jogo funcional, o projeto permitiu explorar desafios relacionados à imersão, ao desempenho em dispositivos móveis e à adaptação de interfaces para ambientes virtuais.

O resultado é uma experiência que procura combinar a tensão dos jogos de sobrevivência com a sensação de presença proporcionada pela Realidade Virtual.

---

### Aviso

Este projeto foi desenvolvido exclusivamente para fins acadêmicos e educacionais, sem finalidade comercial.

**SeNaf** é um projeto independente inspirado em elementos de jogos de terror e sobrevivência, não possuindo vínculo oficial com a franquia *Five Nights at Freddy's* ou seus criadores.
