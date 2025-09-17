<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-box">
        <router-link to="/" href="index.html" class="header-logo logo">
          <img src="../assets/images/logo.png" alt="logo">
        </router-link>
        <div class="footer-nav">
          <ul>
            <li>
              <a href="#">
                Ресторанам
              </a>
            </li>
            <li>
              <a href="#">
                Курьерам
              </a>
            </li>
            <li>
              <a href="#">Пресс-центр</a>
            </li>
            <li>
              <a href="#">
                Контакты
              </a>
            </li>
          </ul>
        </div>
        <div class="footer-social">
          <img src="../assets/images/social/ins.png" alt="ins">
          <img src="../assets/images/social/fb.png" alt="fb">
          <img src="../assets/images/social/vk.png" alt="vk">
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: "Footer"
}
</script>

<style scoped>
.footer {
  padding: 60px 0;
  display: flex;
  align-items: center;
  min-height: 156px;
}

.footer-box {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 36px;
  flex-wrap: wrap;
}

.footer-nav {
  flex-grow: 1;
}

.footer-nav ul {
  padding: 0;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 15px;
  flex-wrap: wrap;
}

.footer-nav ul li {
  font-weight: 400;
  font-size: 18px;
  color: rgba(89, 89, 89, 1);
}

.footer-social {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 20px;
}
</style>