# Fase 6: veículo (opcional, carregado sob demanda)

**Objetivo:** um carro realista na vaga da garagem, com troca de cor, **sem pesar na página**.

## O que foi feito no projeto original

- Primeira versão: sedã **procedural**, depois um **Toyota SW4 2022** real (malha convertida do SketchUp `.skp` para **GLB**, ≈ 105 mil triângulos, 11 malhas por papel de material).
- **Primeiro embutido em base64** (≈ 5,9 MB dentro do HTML). Isso deixava a página pesada para quem nem queria ver o carro. **Versão final: o GLB fica num arquivo separado (`sw4.glb`, ≈ 4,4 MB) e só é baixado quando a pessoa marca "Carro SW4" no painel.** A página inicial tem ≈ 300 KB.
- Seção `VEÍCULO` da implementação de referência: `CAR_URLS`, `fetchCarGLB()`, `loadCar()`, `setCarVisible(on)`, `setCarColor(nome)`.
- **Padrão: desligado.** O carro não existe na cena até a primeira vez que a caixa é marcada; depois disso só alterna `visible`. Ao ligar, `setCarVisible` coloca o retângulo da vaga (`CAR_RECT`) em `obstacles` (colisão do modo Caminhar); ao desligar, tira.
- O download mostra "Carregando o carro SW4 (~4,4 MB)…" e, se falhar, desmarca a caixa e avisa que não foi possível carregar. Cache: `fetch(url, { cache: 'force-cache' })`. Um GLB com menos de 1 MB é tratado como download incompleto.
- **Parse sem `loader.load`:** `GLTFLoader().parse(arrayBuffer, '', ok, fail)` com o `ArrayBuffer` do `fetch`.
- **Cor** (`setCarColor`): o seletor "Cor do SW4" só aparece com o carro ligado e altera o material `pintura`.
- **Pintura conforme fotos:** `splitMeshByTriangle(mesh, pred, mat)` separa triângulos por região (colunas, teto, frisos, estribos em preto; aros grafite; placa branca). As bordas não são perfeitas.

## Como adaptar

1. **Pergunte** se a pessoa quer carro e **qual**. Peça o arquivo (GLB, ou SKP/OBJ para converter). Modelos protegidos por licença não podem ser baixados por você: use o que a pessoa fornecer e **cite a autoria** no cabeçalho do módulo.
2. Converta para GLB, reduza polígonos e texturas (alvo: poucos MB) e **publique `sw4.glb` ao lado do HTML** (mesma pasta). Se o HTML for aberto de outro endereço, acrescente a URL pública do arquivo em `CAR_URLS`.
3. Ajuste escala (carro de passeio ≈ 4,5 m × 1,8 m), `CAR_RECT` (a vaga da planta) e rotação.
4. **Sem carro:** apague o módulo de veículo e as linhas "Carro" e "Cor" do painel. Declare.
5. Pintura específica: abra o modelo, veja as coordenadas e ajuste `SW4_BLACK_BODY` e `SW4_BLACK_CHROME`.

## Verificação

- Página inicial leve e **sem o carro**; marcar a caixa baixa o GLB, mostra o carro dentro da vaga, sem atravessar muro ou pilar; desmarcar esconde e libera a colisão.
- A cor troca pelo seletor. Teste com o `sw4.glb` **ausente** (falha tratada, caixa desmarca).
- **Artefato publicado:** o visualizador de artefatos pode bloquear `fetch`. Se for o seu caso, hospede a página em servidor próprio (`build.py --standalone`) e leve o `sw4.glb` junto.
