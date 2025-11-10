
---

# 🧩 Utilitários Comuns (Helpers)

Este módulo contém um conjunto de funções utilitárias escritas em **TypeScript**, utilizadas para formatação de dados, manipulação de strings, geração de *query strings* e composição de classes CSS com **TailwindCSS**.

Essas funções são úteis para padronizar comportamentos repetitivos em projetos **React + Tailwind + TypeScript**.

---

## 📦 Dependências

As bibliotecas utilizadas são:

* [`clsx`](https://www.npmjs.com/package/clsx) – Combina condicionalmente nomes de classes.
* [`tailwind-merge`](https://www.npmjs.com/package/tailwind-merge) – Resolve conflitos entre classes do Tailwind.
* [`date-fns`](https://date-fns.org/) – Manipulação e formatação de datas.
* [`dayjs`](https://day.js.org/) – Alternativa leve para manipulação de datas.
* Localização em português (`dayjs/locale/pt`).

Instalação recomendada:

```bash
npm install clsx tailwind-merge date-fns dayjs
```

---

## ⚙️ Funções Disponíveis

### 1. `cn(...inputs: ClassValue[])`

Função auxiliar para combinar múltiplas classes CSS de forma limpa e segura.

#### Exemplo:

```tsx
<div className={cn("p-4", condition && "bg-green-500")}>
  Conteúdo
</div>
```

> Combina as classes e remove duplicatas conflitantes do Tailwind (`bg-red-500` vs `bg-green-500`).

---

### 2. `formatarData(dataStr?: string): string`

Formata uma string de data ISO (`YYYY-MM-DD` ou `YYYY-MM-DDTHH:mm:ss`) para o formato **`dd-MM-yyyy`** ou **`dd-MM-yyyy - HH:mm hora`**.

#### Exemplo:

```ts
formatarData("2025-11-10")        // "10-11-2025"
formatarData("2025-11-10T15:30")  // "10-11-2025 - 15:30 hora"
```

> Usa `date-fns` para garantir validação e formatação corretas.

---

### 3. `getShortName(fullName?: string): string`

Extrai o **primeiro e último nome** de um nome completo.

#### Exemplo:

```ts
getShortName("Maria Fernanda Silva") // "Maria Silva"
getShortName("Carlos")               // "Carlos"
```

> Ideal para exibir nomes resumidos em dashboards ou perfis de utilizador.

---

### 4. `buildQueryString(params: Record<string, any>): string`

Gera uma *query string* a partir de um objeto JavaScript.

#### Exemplo:

```ts
buildQueryString({ nome: "João", idade: 25, ativo: true })
// "nome=Jo%C3%A3o&idade=25&ativo=true"
```

> Ignora chaves com valores `undefined`.

---

### 5. `formatDate(date: string, options?: Intl.DateTimeFormatOptions): string`

Formata uma data em formato textual, respeitando a **localização portuguesa (`pt-PT`)**.

#### Exemplo:

```ts
formatDate("2025-11-10")
// "10 de novembro de 2025"

formatDate("2025-11-10T15:30", { day: "2-digit", month: "2-digit", year: "numeric" })
// "10/11/2025"
```

> Usa `dayjs` internamente e `Intl.DateTimeFormat` para formatação localizada.

---

## 🧠 Extras Internos

### `isISODate(str: string): boolean`

Função interna auxiliar usada por `formatarData` para verificar se a string está no formato ISO (`YYYY-MM-DD`).

---

## 🧾 Licença

Este módulo é de uso livre sob a licença **MIT**.
Podes reutilizá-lo em qualquer projeto pessoal ou profissional.

---

## ✨ Autor

**Kevin Sousa**
💻 Desenvolvido para padronizar formatação e lógica comum em projetos React + Tailwind.

---

