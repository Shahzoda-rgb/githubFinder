<template>
  <Navbar @searchUser="updateUser" />
  <Main :searchedUser="searchedUser" />
</template>

<script>
import Navbar from "@/components/Navbar.vue";
import Main from "@/components/Main.vue";
export default {
  data() {
    return {
      searchedUser: null,
    };
  },
  components: {
    Navbar,
    Main,
  },
  methods: {
    updateUser(username) {
      this.searchedUser = username;
    },
  },
};
</script>

<style>
</style>