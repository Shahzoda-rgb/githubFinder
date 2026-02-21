<template>
  <main>
    <div class="container">
      <div class="main_view">
        <div v-if="loading">Loading...</div>
        <div v-if="error" class="error">{{ error }}</div>

        <div class="user_account">
          <div v-if="user" class="user-card">
            <div class="image_user">
              <img :src="user.avatar_url" class="img_user" />
              <a :href="user.html_url" target="_blank" class="link_user"
                >Посетить</a>
            </div>

            <div class="user_info">
              <h3 class="user_login">{{ user.login }}</h3>
              <p><strong>Подписчиков:</strong> {{ user.followers }}</p>
              <p><strong>Подписок:</strong> {{ user.following }}</p>
              <p><strong>Репозиториев:</strong> {{ user.public_repos }}</p>
              <p>
                <strong>Создан:</strong>
                {{ formattedDate(user.created_at) }}
              </p>
            </div>
          </div>
        </div>

        <div v-if="repos.length" class="sort-container">
          <span class="sort-label">Сортировка:</span>
          <div class="sort-buttons">
            <button
              @click="setSort('alphabet')"
              :class="{ active: sortType === 'alphabet' }"
            >
              Имя
            </button>
            <button
              @click="setSort('stars')"
              :class="{ active: sortType === 'stars' }"
            >
              Звёзды
            </button>
            <button
              @click="setSort('date')"
              :class="{ active: sortType === 'date' }"
            >
              Дата
            </button>
          </div>
        </div>

        <div v-if="repos.length" class="repos">
          <ul class="repo_list">
            <li v-for="repo in repos" :key="repo.id" class="repo_card">
              <a :href="repo.html_url" target="_blank">{{ repo.name }}</a>
              ⭐ {{ repo.stargazers_count }}
              <br />
              <small>Создан: {{ formattedDate(repo.created_at) }}</small>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </main>
</template>

<script>
export default {
  props: ["searchedUser"],

  data() {
    return {
      user: null,
      repos: [],
      loading: false,
      error: null,
      sortType: "alphabet",
    };
  },

  watch: {
    searchedUser: {
      immediate: true,
      handler(value) {
        if (value) this.fetchData(value);
      },
    },
  },

  methods: {
    async fetchData(username) {
      this.loading = true;
      this.error = null;

      try {
        const userRes = await fetch(`https://api.github.com/users/${username}`);
        if (!userRes.ok) throw new Error("Foydalanuvchi topilmadi!");
        this.user = await userRes.json();

        const repoRes = await fetch(
          `https://api.github.com/users/${username}/repos`
        );
        this.repos = await repoRes.json();

        this.sortRepos();
      } catch (e) {
        this.error = e.message;
      } finally {
        this.loading = false;
      }
    },

    setSort(type) {
      this.sortType = type;
      this.sortRepos();
    },

    sortRepos() {
      if (this.sortType === "alphabet") {
        this.repos.sort((a, b) => a.name.localeCompare(b.name));
      }
      if (this.sortType === "stars") {
        this.repos.sort((a, b) => b.stargazers_count - a.stargazers_count);
      }
      if (this.sortType === "date") {
        this.repos.sort(
          (a, b) => new Date(b.created_at) - new Date(a.created_at)
        );
      }
    },

    formattedDate(date) {
      return new Date(date).toLocaleDateString("uz-UZ", {
        year: "numeric",
        month: "long",
        day: "numeric",
      });
    },
  },
};
</script>

<style>
.main_view {
  margin-top: 30px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.user-card {
  width: 340px;
  height: 190px;
  padding: 20px;
  display: flex;
  gap: 10px;
  border: 3px solid rgb(23, 124, 124);
  background-color: #fff;
  border-radius: 20px;
}

.img_user {
  width: 120px;
  height: 120px;
  border-radius: 50%;
}

.link_user {
  height: 22px;
  margin-top: 5px;
  font-family: "RR";
  font-size: 14px;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #fff;
  background-color: rgb(23, 124, 124);
  border-radius: 10px;
}

.user_info {
  height: 180px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.user_login {
  margin-bottom: 5px;
  font-family: "RM";
  font-size: 18px;
}

.sort-container {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 20px;
}

.sort-label {
  font-weight: normal;
  font-size: 16px;
}

.sort-buttons {
  display: flex;
  gap: 50px;
}

.sort-buttons button {
  width: 100px;
  height: 30px;
  border-radius: 8px;
  background: #fff;
  cursor: pointer;
  font-size: 14px;
  transition: 0.2s ease;
}

.sort-buttons button:hover {
  background: #ddd;
}

.sort-buttons .active {
  background: #333;
  color: white;
}

.repos {
  margin: 20px 0;
}

.repo_list {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 30px;
}

.repo_card {
  width: 300px;
  padding: 20px;
  border-radius: 10px;
  background: #fff;
  box-sizing: border-box;
}

.error {
  color: red;
}

@media (max-width: 1000px) {
  .repo_card {
    width: 280px;
    padding: 16px;
  }
}

@media (max-width: 940px) {
  .repo_card {
    width: 260px;
    padding: 14px;
  }
}

@media (max-width: 880px) {
  .repo_card {
    width: 240px;
    padding: 10px;
  }
}

@media (max-width: 810px) {
  .repo_card {
    width: 260px;
    padding: 14px;
  }
}

@media (max-width: 600px) {
  .repo_card {
    width: 240px;
    padding: 12px;
  }
  .repo_list {
    gap: 28px;
  }
}

@media (max-width: 560px) {
  .repo_card {
    width: 220px;
    padding: 10px;
  }

  .repo_list {
    gap: 26px;
  }
}

@media (max-width: 510px) {
  .sort-label {
    font-size: 14px;
  }

  .sort-buttons {
    gap: 45px;
  }

  .sort-buttons button {
    width: 90px;
    height: 28px;
  }

  .repo_card {
    width: 210px;
  }
  
  .repo_list {
    gap: 24px;
  }
}

@media (max-width: 480px) {
  .sort-buttons {
    gap: 40px;
  }

  .repo_card {
    width: 200px;
  }
  
  .repo_list {
    gap: 20px;
  }
}

@media (max-width: 450px) {
  .repo_card {
    width: 280px;
    padding: 16px;
  }

  .sort-buttons {
    gap: 20px;
  }

  .user-card {
    width: 330px;
    height: 180px;
    padding: 18px;
    gap: 9px;
  }

  .img_user {
    width: 110px;
    height: 110px;
  }

  .user_info {
    height: 170px;
  }

  .user_login {
    font-size: 16px;
  }
}

@media (max-width: 380px) {
  .user-card {
    width: 320px;
    height: 170px;
    padding: 16px;
    gap: 7px;
  }

  .img_user {
    width: 100px;
    height: 100px;
  }

  .user_info {
    height: 160px;
  }

  .user_login {
    font-size: 15px;
  }
}

@media (max-width: 360px) {
  .user-card {
    width: 310px;
    height: 165px;
    padding: 15px;
  }

  .img_user {
    width: 90px;
    height: 90px;
  }

  .user_info {
    height: 150px;
  }
}
</style>