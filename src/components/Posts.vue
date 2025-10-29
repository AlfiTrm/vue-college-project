<template>
  <div class="max-w-xl mx-auto mt-10 bg-white shadow-lg rounded-xl p-6">
    <h1 class="text-2xl font-semibold text-gray-800 mb-6 text-center">
      📜 Post List
    </h1>

    <div class="flex gap-2 mb-6">
      <input
        v-model="newTitle"
        type="text"
        placeholder="Tulis judul post baru..."
        class="flex-1 border border-gray-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400"
      />
      <button
        @click="addPost"
        class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition duration-150"
      >
        Tambah
      </button>
    </div>

    <ul v-if="posts.length" class="space-y-3">
      <li
        v-for="post in posts"
        :key="post.id"
        class="flex justify-between items-center bg-gray-50 hover:bg-gray-100 px-4 py-3 rounded-lg transition"
      >
        <span class="font-medium text-gray-700 truncate w-2/3">{{
        post.title
        }}</span>
        <div class="flex gap-2">
          <button
            @click="editPost(post.id)"
            class="bg-yellow-400 hover:bg-yellow-500 text-white px-3 py-1 rounded-lg text-sm"
          >
            Edit
          </button>
          <button
            @click="removePost(post.id)"
            class="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded-lg text-sm"
          >
            Hapus
          </button>
        </div>
      </li>
    </ul>

    <p v-else class="text-center text-gray-500 mt-6">
      Belum ada post yang ditambahkan.
    </p>
    
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { getPosts, createPost, updatePost, deletePost } from "../services/api";

const posts = ref([]);
const newTitle = ref("");

const fetchPosts = async () => {
  try {
    const res = await getPosts();
    posts.value = res.data.data;
  } catch (err) {
    console.error(err);
  }
};

const addPost = async () => {
  if (!newTitle.value.trim()) return alert("Judul tidak boleh kosong!");
  try {
    await createPost({
      user_id: 1,
      title: newTitle.value,
      body: "Isi body default dari frontend",
    });
    newTitle.value = "";
    fetchPosts();
  } catch (err) {
    console.error(err.response?.data || err);
    alert("Gagal menambahkan post! Cek console untuk detail.");
  }
};

const editPost = async (id) => {
  const updatedTitle = prompt("Masukkan judul baru:");
  if (!updatedTitle) return;

  try {
    await updatePost(id, { title: updatedTitle });
    fetchPosts();
  } catch (err) {
    console.error(err);
  }
};

const removePost = async (id) => {
  if (!confirm("Yakin ingin menghapus post ini?")) return;
  try {
    await deletePost(id);
    fetchPosts();
  } catch (err) {
    console.error(err);
  }
};

onMounted(fetchPosts);
</script>
