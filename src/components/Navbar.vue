<template>
  <h2>GITHUB FINDER</h2>
  <div class="container">
    <div class="search_user">
      <input
        v-model="username"
        class="input_navbar"
        type="text"
        placeholder="Введите имя пользователя"
      />
      <button @click="clearName" class="btn_cancel">X</button>
      <button @click="sendUser" class="btn_search">НАЙТИ</button>
    </div>
  </div>
</template>

<script>
export default {
  emits: ["searchUser"],
  data() {
    return {
      username: "",
    };
  },
  methods: {
    sendUser() {
      if (!this.username.trim()) return;
      this.$emit("searchUser", this.username);
    },
    clearName() {
      this.username = "";
    },
  },
};
</script>

<style>
h2 {
  display: flex;
  align-items: center;
  height: 50px;
  padding-left: 30px;
  background-color: #fff;
}

.search_user {
  margin-top: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.input_navbar {
  width: 300px;
  height: 50px;
  padding-left: 30px;
  border-radius: 20px 0 0 20px;
  background-color: #fff;
}

.btn_cancel {
  height: 50px;
  padding: 0 20px;
  display: flex;
  align-items: center;
  color: rgb(179, 34, 34);
  background-color: #fff;
}

.btn_search {
  width: 100px;
  height: 50px;
  color: #fff;
  background-color: black;
  border-radius: 0 20px 20px 0;
}

@media (max-width: 1000px) {
  h2 {
    height: 47px;
    font-size: larger;
  }
  .input_navbar {
    width: 290px;
    height: 47px;
  }
  .btn_cancel {
    height: 47px;
  }
  .btn_search {
    height: 47px;
  }
}

@media (max-width: 800px) {
  h2 {
    height: 45px;
    font-size: larger;
  }
  .input_navbar {
    width: 270px;
    height: 45px;
    padding-left: 27px;
  }
  .btn_cancel {
    height: 45px;
    padding: 0 17px;
  }
  .btn_search {
    width: 90px;
    height: 45px;
    font-size: small;
  }
}

@media (max-width: 600px) {
  h2 {
    height: 42px;
    font-size: medium;
  }
  .input_navbar {
    width: 250px;
    height: 42px;
    padding-left: 25px;
  }
  .btn_cancel {
    height: 42px;
    padding: 0 15px;
  }
  .btn_search {
    width: 80px;
    height: 42px;
    font-size: x-small;
  }
}

@media (max-width: 420px) {
  h2 {
    height: 40px;
    font-size: small;
  }
  .input_navbar {
    width: 230px;
    height: 40px;
    padding-left: 22px;
  }
  .btn_cancel {
    height: 40px;
    padding: 0 12px;
  }
  .btn_search {
    width: 75px;
    height: 40px;
  }
}

@media (max-width: 380px) {
  .input_navbar {
    width: 220px;
    height: 37px;
    padding-left: 18px;
  }
  .btn_cancel {
    height: 37px;
    padding: 0 10px;
  }

  .btn_search {
    width: 70px;
    height: 37px;
  }
}

</style>