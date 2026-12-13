# Btn

**Btn** é uma biblioteca leve para Arduino que lê botões. Ela filtra o ruído causado pelo contato mecânico, oferece suporte a ligações normalmente aberta e normalmente fechada e informa eventos de clique, botão pressionado, liberação e pressão prolongada.

[Read in English](README.md)

## Recursos

- Filtro antirruído (debounce) de 50 ms.
- Modos para botões normalmente abertos (`NA`) e normalmente fechados (`NF`).
- Eventos únicos de clique e liberação.
- Estado contínuo de botão pressionado e detecção configurável de pressão prolongada.
- Nenhuma dependência além do núcleo do Arduino.

## Requisitos

- Arduino IDE ou outro ambiente de compilação compatível com Arduino.
- Uma placa compatível com o núcleo do Arduino.

## Instalação

Copie este repositório para a pasta `libraries` do Arduino, mantendo `Btn.h` e `Btn.cpp` na raiz da pasta `Btn`. Se a Arduino IDE estiver aberta, reinicie-a e inclua a biblioteca assim:

```cpp
#include <Btn.h>
```

## Ligação e inicialização

Crie um objeto do botão informando o pino, o modo de ligação e, opcionalmente, o tempo para detectar uma pressão prolongada, em milissegundos:

```cpp
Btn botao(pino, modo, tempoPressaoMs);
```

- `NA` (normalmente aberto) é o modo padrão. A biblioteca configura o pino como `INPUT`; use um resistor externo de pull-down para evitar que a entrada fique flutuando.
- `NF` (normalmente fechado) configura o pino como `INPUT_PULLUP`. Ligue o botão normalmente fechado entre o pino e o GND.
- O tempo padrão para pressão prolongada é de 3000 ms.

Exemplo de botão normalmente fechado no pino 3, com limite de 3 segundos:

```cpp
Btn botao(3, NF, 3000);
```

## API

Chame estes métodos regularmente dentro de `loop()`. Cada chamada lê a entrada e atualiza o estado filtrado.

| Método | Retorna `true` |
| --- | --- |
| `Clicado()` | Uma vez quando o botão é pressionado. |
| `Segurado()` | Continuamente enquanto o botão permanece pressionado. |
| `Liberado()` | Uma vez quando o botão pressionado é solto. |
| `Temporizado()` | Após o tempo configurado, enquanto o botão continuar pressionado; permanece verdadeiro até a liberação. |

Exemplo:

```cpp
#include <Btn.h>

Btn botao(3, NF, 3000);

void setup() {
  Serial.begin(9600);
}

void loop() {
  if (botao.Clicado()) {
    Serial.println("Botao pressionado");
  }

  if (botao.Segurado()) {
    // O botão está pressionado neste momento.
  }

  if (botao.Temporizado()) {
    Serial.println("Pressao prolongada detectada");
  }

  if (botao.Liberado()) {
    Serial.println("Botao liberado");
  }

  delay(10);
}
```

O exemplo incluído está em [`examples/ExemploBotao/ExemploBotao.ino`](examples/ExemploBotao/ExemploBotao.ino).

## Licença

Este projeto está disponível sob a licença MIT. Consulte [LICENSE](LICENSE) para ver os termos.
