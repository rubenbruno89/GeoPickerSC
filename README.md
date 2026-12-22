# 📍 GeoPicker

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen?style=for-the-badge)
![API Key](https://img.shields.io/badge/API%20Key-N%C3%A3o%20necess%C3%A1ria-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

> Sistema de geolocalização leve, moderno e **100% em um único arquivo HTML** para selecionar latitude e longitude clicando em um mapa *open source*.

Sem backend, sem build, sem chave de API e sem dependências de instalação — basta abrir o arquivo no navegador.
---

**Acesse o site:**  https://rubenbruno89.github.io/GeoPickerSC/

---

## 📋 Sobre o projeto

O **GeoPicker** permite ao usuário escolher um local no mapa e obter, instantaneamente:

- Latitude e longitude (com 6 casas decimais)
- Coordenadas no formato GMS (graus/minutos/segundos)
- Endereço aproximado do ponto selecionado
- Busca por endereço, cidade ou logradouro

É ideal para formulários de cadastro, sistemas de entrega, imobiliárias, inventários, mapas de clientes e qualquer aplicação que precise registrar a localização de um local.

---

## ✨ Funcionalidades

- [x] 🗺️ Mapa interativo com **Leaflet 1.9.4**
- [x] 🖱️ Seleção de ponto por **clique no mapa**
- [x] 📌 Marcador **arrastável** para ajuste fino
- [x] 🔎 Busca de endereços com sugestões automáticas
- [x] 🏠 Endereço reverso (coordenadas → endereço)
- [x] 🧭 Captura da localização atual via **GPS** do navegador
- [x] ⌨️ Ir para uma coordenada digitada manualmente
- [x] 🔄 Conversão automática para **GMS** (graus/min/seg)
- [x] 📋 Botões de **copiar** latitude, longitude e par de coordenadas
- [x] 🗺️ Abrir o ponto no **Google Maps**
- [x] 🗂️ **7 estilos de mapa** (ruas, relevo, claro, escuro, satélite, OSM)
- [x] 🛡️ **Fallback automático** de camada caso uma fonte de tiles falhe
- [x] 💾 Lista de **pontos salvos** com nome
- [x] ⬇️ Exportação dos pontos salvos em **JSON** e **CSV**
- [x] 📱 Layout **responsivo** (desktop e mobile)
- [x] 🔑 **Nenhuma chave de API necessária**

---

## 🖼️ Demonstração

<!-- Adicione uma captura de tela do projeto na pasta docs/ e altere o caminho abaixo -->
<!-- ![GeoPicker](docs/screenshot.png) -->

**Demo online:** https://seu-usuario.github.io/geopicker/

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| **HTML5 / CSS3 / JavaScript** | Interface e lógica (arquivo único) |
| **Leaflet 1.9.4** | Biblioteca de mapas *open source* |
| **Esri MapServer** | Tiles públicos (ruas, relevo, claro, escuro, satélite) — sem token |
| **OpenStreetMap (OSM.de / OSM France)** | Tiles alternativos com dados do OSM |
| **Photon (Komoot)** | Busca de endereços e geocodificação reversa |
| **Nominatim (OSM)** | Fallback de geocodificação reversa |

---

## 🚀 Como executar

### Pré-requisitos

- Navegador moderno (Chrome, Edge, Firefox ou Safari)
- Conexão com a internet (mapa e busca são carregados via CDN)
- Para usar o **GPS**, o acesso precisa ser feito por `http://localhost` ou **HTTPS**

### Opção 1 — Abrir diretamente

1. Baixe ou clone o repositório
2. Abra o arquivo `geopicker.html` (ou `index.html`) no navegador

### Opção 2 — Servidor local (recomendado)

```bash
# Python 3
python -m http.server 8000

# PHP
php -S localhost:8000

# Node.js
npx serve .
```

Depois acesse: http://localhost:8000/geopicker.html

### Opção 3 — GitHub Pages

1. Renomeie o arquivo principal para `index.html`
2. No repositório, vá em **Settings → Pages**
3. Em *Source*, selecione a branch `main` e a pasta `/ (root)`
4. Acesse: `https://seu-usuario.github.io/seu-repositorio/`

---

## 📖 Como usar

1. **Clique no mapa** para selecionar um ponto — as coordenadas aparecem no painel lateral.
2. **Arraste o marcador** para ajustar a posição com mais precisão.
3. Use a **barra de busca** para encontrar um endereço (ex.: *Av. Paulista, São Paulo*).
4. Digite uma **latitude/longitude manual** e clique em *Localizar no mapa*.
5. Clique em 🧭 para usar o **GPS** do dispositivo.
6. Dê um nome ao local e clique em **Salvar** para guardá-lo na lista.
7. Exporte os pontos salvos em **JSON** ou **CSV**, ou copie as coordenadas individualmente.

---

## 🗺️ Camadas de mapa disponíveis

| Estilo | Fonte | Descrição |
|---|---|---|
| **Esri Street** (padrão) | Esri | Mapa de ruas completo |
| **Esri Topo** | Esri | Relevo, curvas de nível e hidrografia |
| **Esri Claro** | Esri | Tema claro (cinza) |
| **Esri Escuro** | Esri | Tema escuro |
| **Esri Satélite** | Esri / Maxar | Imagem de satélite + rótulos |
| **OSM.de** | OpenStreetMap | Mapa padrão do OSM (servidor Alemanha) |
| **OSM France** | OpenStreetMap | Mapa padrão do OSM (servidor França) |

> O projeto **não utiliza** `tile.openstreetmap.org` (retorna erro 403) nem `basemaps.cartocdn.com` (exige API key). Se uma camada falhar, outra é ativada automaticamente e o badge de status no mapa indica a camada ativa.

---

## 📁 Estrutura do projeto

```
/
├── geopicker.html   # Aplicação completa (HTML + CSS + JavaScript)
└── README.md        # Este arquivo
```

---

## 🔌 Integração com seu sistema

### Função pronta de envio

O arquivo já inclui a função `enviarAoSistema()`, que envia o ponto selecionado via `POST`:

```js
async function enviarAoSistema(){
  if(!atual) return toast('Selecione um ponto');
  await fetch('/api/localizacao', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      latitude:  atual.lat,
      longitude: atual.lng,
      endereco:  document.getElementById('endereco').textContent
    })
  });
  toast('Enviado com sucesso!');
}
```

Basta alterar a URL `/api/localizacao` para o endpoint do seu backend e adicionar um botão:

```html
<button class="btn-primary" style="width:100%" onclick="enviarAoSistema()">
  Confirmar local
</button>
```

### Variáveis e funções globais

| Item | Descrição |
|---|---|
| `atual` | Objeto `{ lat, lng }` do ponto selecionado (`null` se nenhum) |
| `pontos` | Array de pontos salvos: `{ nome, latitude, longitude, endereco }` |
| `definirPonto(lat, lng, zoom)` | Move o marcador e atualiza o painel |
| `salvarPonto()` / `renderSalvos()` | Gerencia a lista de pontos salvos |
| `exportarJSON()` / `exportarCSV()` | Exporta os pontos salvos |
| `minhaLocalizacao()` | Busca a posição via GPS |
| `irParaManual()` | Vai para a coordenada digitada |
| `limpar()` | Remove a seleção atual |

### Via iframe + `postMessage`

Adicione no GeoPicker um botão de confirmação:

```js
function confirmar() {
  if (!atual) return;
  parent.postMessage({
    tipo: 'geopicker:coordenada',
    latitude: atual.lat,
    longitude: atual.lng
  }, '*');
}
```

E na página pai, escute o evento:

```js
window.addEventListener('message', (e) => {
  if (e.data?.tipo === 'geopicker:coordenada') {
    console.log('Latitude:', e.data.latitude);
    console.log('Longitude:', e.data.longitude);
  }
});
```

---

## ⚙️ Personalização

### Local inicial do mapa

Altere a linha de inicialização do Leaflet:

```js
const map = L.map('map').setView([-15.7801, -47.9292], 4);
//                           ↑ latitude  ↑ longitude   ↑ zoom
```

### Tema / cores

Edite as variáveis CSS no `:root`:

```css
:root {
  --bg:      #0f1420;
  --panel:   #171d2b;
  --brand:   #3b82f6;
  --brand-2: #22d3ee;
}
```

### Adicionar uma nova camada de mapa

```js
const minhasCamadas = {
  minha: L.tileLayer('https://exemplo.com/{z}/{x}/{y}.png', {
    maxZoom: 18,
    attribution: '&copy; Fonte do mapa'
  })
};
```

Depois inclua a camada no objeto `camadas`, no array `ORDEM` e uma `<option>` no `<select id="camada">`.

---

## ❓ Solução de problemas

| Problema | Causa provável | Solução |
|---|---|---|
| Mapa aparece em branco | Sem internet ou CDN bloqueada | Verifique a conexão e o console do navegador (F12). O código tenta um CDN alternativo automaticamente. |
| Erro **403 — Access blocked** | Uso de `tile.openstreetmap.org` | Esta versão não usa esse servidor. Não o reintroduza sem seguir a [política de uso de tiles do OSM](https://operations.osmfoundation.org/wiki/Tile_Usage_Policy). |
| **API KEY REQUIRED** | Uso de `basemaps.cartocdn.com` | Esta versão não usa CARTO. Use as camadas Esri/OSM já incluídas. |
| GPS bloqueado / permissão negada | Página aberta via `file://` ou sem HTTPS | Sirva o arquivo por `http://localhost` ou HTTPS. |
| Busca sem resultados | Servidor Photon indisponível | Tente novamente ou use a entrada manual de coordenadas. |
| Endereço não aparece | Ponto sem cadastro ou serviço fora do ar | As coordenadas continuam válidas; o painel mostra o par lat/lng. |
| Pontos salvos somem ao recarregar | Os pontos ficam apenas em memória | Persistência em `localStorage` está no roadmap. |

---

## ⚠️ Limitações

- Os tiles públicos da Esri e dos servidores voluntários do OSM são gratuitos, mas sujeitos às **respectivas políticas de uso**. Para aplicações de produção com alto volume, considere hospedar seu próprio servidor de tiles.
- A busca utiliza o serviço público **Photon** e o fallback **Nominatim** (limite de ~1 requisição/segundo).
- O endereço retornado é **aproximado** e depende do cadastro do local.
- Os pontos salvos ficam apenas na memória do navegador (são perdidos ao recarregar a página).

---

## 🗺️ Roadmap

- [x] Seleção de ponto, busca, GPS e exportação
- [ ] Persistência dos pontos em `localStorage`
- [ ] Desenho de raio de cobertura / polígono de área
- [ ] Múltiplos marcadores simultâneos
- [ ] Busca por CEP (ViaCEP)
- [ ] Integração com MySQL / PostGIS
- [ ] Testes automatizados

Contribuições são bem-vindas!

---

## 🤝 Contribuindo

1. Faça um *fork* do projeto
2. Crie uma branch: `git checkout -b minha-feature`
3. Faça suas alterações e commit: `git commit -m "feat: nova funcionalidade"`
4. Envie para o repositório: `git push origin minha-feature`
5. Abra um *Pull Request*

---

## 📄 Licença

Este projeto está licenciado sob a licença **MIT**. Veja o arquivo `LICENSE` para mais detalhes.

---

## 🙏 Créditos

- [Leaflet](https://leafletjs.com/) — biblioteca de mapas
- [Esri](https://www.esri.com) — tiles públicos (Streets, Topo, Light, Dark e Imagery)
- [OpenStreetMap](https://www.openstreetmap.org) — dados cartográficos
- [Photon / Komoot](https://photon.komoot.io) — busca e geocodificação
- [OSM Deutschland](https://tile.openstreetmap.de) e [OSM France](https://www.openstreetmap.fr) — servidores de tiles OSM
