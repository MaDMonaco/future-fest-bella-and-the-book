# 🕰️ Future Fest — Bella and the Book

Experiência web narrativa construída em **HTML e CSS** para o **Future Fest**. A personagem **Book**, uma inteligência artificial que traduz a visão de futuro em uma viagem no tempo, apresenta o **ODS 4 da ONU (Educação de Qualidade)** e convida o visitante a imaginar como será o futuro da educação.

## ✨ Fluxo da experiência

| Página | Conteúdo |
| ------ | -------- |
| `index.html` | Boas-vindas: "Olá!! Nós somos a Bella and the Book!!" com o botão **Embarcar**. |
| `pg2.html` | Pergunta o nome do visitante (**"Digite ou fale o seu nome"**). |
| `pg3.html` | A personagem Book se apresenta e explica que representa o ODS 4 — Educação de Qualidade. |
| `pg4.html` | Convida a imaginar o futuro da educação. |
| `pg5.html` | Momento de reflexão ("Pense por alguns segundos"). |
| `pg6.html` | "Agora é sua vez!!" — campo para contar o que pensou. |
| `pg7.html` | Tela de transição ("O futuro está sendo criado agora"). |
| `final.html` | Mostra o resultado e permite **Reiniciar** a experiência. |

A navegação acontece por botões **Voltar** / **Continuar** em cada página.

## 🛠️ Tecnologias

- HTML5
- CSS3 (layout em tela cheia, imagem de fundo fixa, responsividade básica)
- Google Fonts: [Great Vibes](https://fonts.google.com/specimen/Great+Vibes)

## 📁 Estrutura

```text
index.html          # Página inicial
pg2.html ... pg7.html  # Etapas da narrativa
final.html          # Página final
CSS/
└── style.css       # Estilos compartilhados (.Hero, .HeroText, .HeroBtn...)
IMG/
├── BACKGROUNG.png  # Fundo usado pelo CSS
└── Background.png  # Arte de fundo alternativa
PY/
└── app.py          # Vazio (resquício da integração com Flask)
```

## ▶️ Como executar

Abra `index.html` diretamente no navegador ou sirva a pasta com um servidor local:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## 📝 Observações

- As páginas referenciam um arquivo `JS/script.js` que **não está incluído nesta pasta** (o campo de nome e a página final não têm comportamento dinâmico sem ele).
- `PY/app.py` está vazio. A integração com back-end Flask/OpenAI que deu origem a esta narrativa está no projeto relacionado **`ai-experience-mundo-perfeito`**.
- O código foi mantido como entregue originalmente.
