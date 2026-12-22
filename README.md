# Trilha HSK

Aplicativo web de estudos de mandarim organizado pelos níveis da prova HSK (1 a 6).

- Plano de estudos personalizado (meta, data da prova, minutos e dias por semana)
- Flashcards com repetição espaçada
- Exercícios de vocabulário, gramática, leitura, escrita, audição e pronúncia
- Atividades práticas, metas diárias, lembrete e acompanhamento visual do progresso

É uma página única (`index.html`), sem build. Para rodar localmente, abra o arquivo no navegador.

Fora do Claude, o progresso fica salvo no `localStorage` do navegador. O áudio usa a voz em chinês do sistema, e a pronúncia usa o reconhecimento de voz do navegador (Chrome, Edge ou Safari).

## Acesso

Publicado com GitHub Pages a partir da raiz do ramo `main`: https://belker1.github.io/trilha-hsk/

## Hospedagem

O histórico da publicação e o roteiro para hospedar o app num servidor Proxmox estão em [docs/hospedagem.md](docs/hospedagem.md).

## Bibliotecas incluídas

- `vendor/pinyin-pro.js`: [pinyin-pro](https://github.com/zh-lx/pinyin-pro) 3.29.5, licença MIT (`vendor/pinyin-pro.LICENSE`). É carregada só na prática de pronúncia, para descobrir o pinyin de qualquer caractere reconhecido.
