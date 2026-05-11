<template>
  <div class="container">
    <h1>Gerenciamento de Livros</h1>

    <form @submit.prevent="salvarLivro" class="form">
      <input v-model.trim="formulario.titulo" placeholder="Título" />
      <input v-model.trim="formulario.autor" placeholder="Autor" />
      <input v-model.trim="formulario.isbn" placeholder="ISBN" />
      <input
        v-model.number="formulario.preco"
        type="number"
        step="0.01"
        placeholder="Preço"
      />

      <select v-model="formulario.genero">
        <option value="">Selecione o gênero</option>
        <option v-for="g in generos" :key="g" :value="g">{{ g }}</option>
      </select>

      <button type="submit">
        {{ livroEditandoId ? "Atualizar" : "Salvar" }}
      </button>

      <button type="button" v-if="livroEditandoId" @click="cancelarEdicao">
        Cancelar
      </button>
    </form>

    <ul v-if="erros.length" class="errors">
      <li v-for="erro in erros" :key="erro">{{ erro }}</li>
    </ul>

    <div class="filters">
      <select v-model="filtroGenero">
        <option value="Todos">Todos</option>
        <option v-for="g in generos" :key="g" :value="g">{{ g }}</option>
      </select>

      <select v-model="ordenacao">
        <option value="titulo">Ordenar por Título</option>
        <option value="preco">Ordenar por Preço</option>
      </select>
    </div>

    <table>
      <thead>
        <tr>
          <th>Título</th>
          <th>Autor</th>
          <th>ISBN</th>
          <th>Preço</th>
          <th>Gênero</th>
          <th>Ações</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="livro in livrosFiltrados" :key="livro.id">
          <td>{{ livro.titulo }}</td>
          <td>{{ livro.autor }}</td>
          <td>{{ livro.isbn }}</td>
          <td>R$ {{ livro.preco.toFixed(2) }}</td>
          <td>{{ livro.genero }}</td>
          <td>
            <button @click="editarLivro(livro)">Editar</button>
            <button @click="removerLivro(livro.id)">Excluir</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup lang="ts">
import { computed, reactive, ref, watch, onMounted } from "vue";

interface Livro {
  id: string;
  titulo: string;
  autor: string;
  isbn: string;
  preco: number;
  genero: string;
}

const generos = [
  "Ficção Científica",
  "Romance",
  "Terror",
  "Fantasia",
  "Biografia",
  "História",
];

const livros = ref<Livro[]>([]);
const erros = ref<string[]>([]);
const livroEditandoId = ref<string | null>(null);
const filtroGenero = ref("Todos");
const ordenacao = ref<"titulo" | "preco">("titulo");

const formulario = reactive<Livro>({
  id: "",
  titulo: "",
  autor: "",
  isbn: "",
  preco: 0,
  genero: "",
});

function carregarLocalStorage() {
  const dados = localStorage.getItem("livros");
  if (dados) livros.value = JSON.parse(dados);
}

function salvarLocalStorage() {
  localStorage.setItem("livros", JSON.stringify(livros.value));
}

watch(livros, salvarLocalStorage, { deep: true });

onMounted(() => {
  carregarLocalStorage();
});

function validarFormulario() {
  const listaErros: string[] = [];

  if (
    !formulario.titulo ||
    !formulario.autor ||
    !formulario.isbn ||
    !formulario.genero
  ) {
    listaErros.push("Todos os campos são obrigatórios.");
  }

  if (formulario.preco <= 0) {
    listaErros.push("Preço deve ser maior que zero.");
  }

  const isbnDuplicado = livros.value.find(
    (l) => l.isbn === formulario.isbn && l.id !== livroEditandoId.value,
  );

  if (isbnDuplicado) {
    listaErros.push("ISBN já cadastrado.");
  }

  erros.value = listaErros;
  return listaErros.length === 0;
}

function salvarLivro() {
  if (!validarFormulario()) return;

  if (livroEditandoId.value) {
    livros.value = livros.value.map((l) =>
      l.id === livroEditandoId.value ? { ...l, ...formulario } : l,
    );
  } else {
    livros.value.push({
      ...formulario,
      id: crypto.randomUUID(),
    });
  }

  limparFormulario();
}

function editarLivro(livro: Livro) {
  livroEditandoId.value = livro.id;
  Object.assign(formulario, livro);
}

function removerLivro(id: string) {
  livros.value = livros.value.filter((l) => l.id !== id);
  if (livroEditandoId.value === id) limparFormulario();
}

function limparFormulario() {
  formulario.titulo = "";
  formulario.autor = "";
  formulario.isbn = "";
  formulario.preco = 0;
  formulario.genero = "";
  livroEditandoId.value = null;
  erros.value = [];
}

function cancelarEdicao() {
  limparFormulario();
}

const livrosFiltrados = computed(() => {
  let lista = [...livros.value];

  if (filtroGenero.value !== "Todos") {
    lista = lista.filter((l) => l.genero === filtroGenero.value);
  }

  if (ordenacao.value === "titulo") {
    lista.sort((a, b) => a.titulo.localeCompare(b.titulo));
  } else {
    lista.sort((a, b) => a.preco - b.preco);
  }

  return lista;
});
</script>
