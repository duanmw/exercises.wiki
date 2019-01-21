> Login.vue  
```vue
<template>
  <div class="box">
    <h2 class="align-center">登录</h2>

    <mu-text-field
      full-width
      label="邮箱"
      @blur="checkEmail()"
      label-float
      hintText="请输入邮箱"
      type="email"
      icon="email"
      v-model="email"
      :errorText="errorEmailMsg"
    />
    <br>
    <mu-text-field
      full-width
      label="密码"
      label-float
      hintText="请输入密码"
      type="password"
      icon="locked"
      v-model="password"
      @blur="checkPassword()"
      :errorText="errorPasswordMsg"
    />

    <div class="register-btn">
      <mu-button color="primary" @click="register" full-width>登录</mu-button>
    </div>
    <div class="align-center pd20">
      <router-link to="/register">前往注册</router-link>
      <div class="separate"></div>
      <router-link to="/register">忘记密码</router-link>
    </div>
    <div v-show="false">{{isEmail}}{{isPassword}}</div>
    <!-- 页面必须引用计算属性，否则计算属性里的方法不执行 -->
  </div>
  <!-- </mu-col> -->
  <!-- </mu-row> -->
</template>
<script>
export default {
  data() {
    return {
      email: '',
      password: '',
      errorEmailMsg: '',
      errorPasswordMsg: '',
      controll: true, // 控制“获取”按钮禁用状态
      verifyBtn: '获取',
    };
  },
  methods: {
    register() {
      this.checkEmail();
      this.checkVCode();
      this.checkPassword();
      if (this.isEmail && this.isVCode && this.isPassword) {
        this.$toast.info('注册');
      } else this.$toast.warning('未注册');
    },
    checkEmail() {
      // console.log(value);
      if (this.isEmail) {
        this.errorEmailMsg = '';
      } else {
        this.errorEmailMsg = '邮箱格式不正确';
      }
    },
    checkPassword() {
      if (this.isPassword) {
        this.errorPasswordMsg = '';
      } else {
        this.errorPasswordMsg = '密码必须为6-10位';
      }
    },
  },

  computed: {
    isEmail() {
      // 根据email值的变化返回bool值
      const emailReg = /^([A-Za-z0-9_\-\.])+\@([A-Za-z0-9_\-\.])+\.([A-Za-z]{2,4})$/;
      if (emailReg.test(this.email)) {
        // 邮箱格式正确为true，错误为false
        this.errorEmailMsg = ''; // 邮箱格式正确时，清除错误提示
        return true;
      }
      return false;
    },
    isPassword() {
      // 根据输入密码password返回返回bool值
      if (this.password) {
        if (this.password.length >= 6 && this.password.length <= 10) {
          this.errorPasswordMsg = ''; // 密码格式正确时，清除错误提示
          return true;
        }
        this.errorPasswordMsg = '密码必须为6-10位';
        return false;
      }
      return false;
    },
  },
  created() {
    // this.tableData = this.tableData1[0]
  },
};
</script>

<style lang="less" scoped>
.box {
  .register-btn {
    // padding: 4%;
  }
}
@media screen and (min-width: 300px) and (max-width: 380px) {
  .box {
    padding: 6%;
    // width: 94%;
    min-width: 320px;
  }
}
@media screen and (min-width: 381px) {
  .box {
    padding: 3%;
    width: 380px;
    border: 1px solid rgb(204, 219, 235);
    margin: 0 auto;
  }
}
</style>

```
> Register.vue  
```vue
<template>
  <div class="box">
    <h2 class="align-center">注册</h2>
    <div class="left-box">
      <mu-text-field
        full-width
        label="邮箱"
        @blur="checkEmail()"
        label-float
        hintText="请输入邮箱"
        type="email"
        icon="email"
        v-model="email"
        :errorText="errorEmailMsg"
      />
    </div>

    <div class="right-box">
      <mu-tooltip content="此邮箱用于获取验证码或通知消息">
        <mu-button small color="#aaa" icon>
          <mu-icon v-show="!isEmail" value=":icon ion-md-help-circle-outline"></mu-icon>
          <mu-icon
            v-show="isEmail"
            size="20"
            value=":icon ion-md-checkmark-circle-outline"
            color="blue"
          ></mu-icon>
        </mu-button>
      </mu-tooltip>
    </div>
    <br>
    <div class="left-box">
      <mu-text-field
        full-width
        label="验证码"
        @blur="checkVCode()"
        label-float
        hintText="请输入验证码"
        type="text"
        icon="verified_user"
        v-model="verifyCode"
        :errorText="errorVCodeMsg"
        prefix="#"
      />
    </div>

    <div class="right-box">
      <mu-button
        color="primary"
        full-width
        flat
        :disabled="!(isEmail&&controll)"
        @click="send"
      >{{verifyBtn}}</mu-button>
    </div>
    <br>
    <div class="left-box">
      <mu-text-field
        full-width
        label="密码"
        label-float
        hintText="请输入密码"
        type="password"
        icon="locked"
        v-model="password"
        @blur="checkPassword()"
        :errorText="errorPasswordMsg"
      />
    </div>

    <div class="right-box">
      <mu-tooltip content="密码为6-10字符">
        <mu-button small color="#aaa" icon>
          <mu-icon v-show="!isPassword" value=":icon ion-md-help-circle-outline"></mu-icon>
          <mu-icon
            v-show="isPassword"
            size="20"
            value=":icon ion-md-checkmark-circle-outline"
            color="blue"
          ></mu-icon>
        </mu-button>
      </mu-tooltip>
    </div>
    <div class="register-btn">
      <mu-button color="primary" @click="register" full-width>注册</mu-button>
    </div>
    <div class="align-center pd20">
      <router-link to="/login">前往登录</router-link>
    </div>
    <div v-show="false">{{isEmail}}{{isVCode}} {{isPassword}}</div>
    <!-- 页面必须引用计算属性，否则计算属性里的方法不执行 -->
  </div>
</template>
<script>
export default {
  data() {
    return {
      email: '',
      verifyCode: '',
      password: '',
      errorEmailMsg: '',
      errorVCodeMsg: '',
      errorPasswordMsg: '',
      controll: true, // 控制“获取”按钮禁用状态
      verifyBtn: '获取',
    };
  },
  methods: {
    send() {
      this.$toast.info('验证码已发送至您的邮箱');
      this.controll = false; // 禁用按钮
      // console.log("send---");
      let num = 5;
      // this.verifyBtn = num + "s";
      const timeId = setInterval(() => {
        this.verifyBtn = `${--num}s`;
        if (num == 0) {
          clearInterval(timeId);
          this.verifyBtn = '重新获取';
          this.controll = true; // 恢复按钮可用
        }
      }, 1000);
    },
    register() {
      this.checkEmail();
      this.checkVCode();
      this.checkPassword();
      if (this.isEmail && this.isVCode && this.isPassword) {
        this.$toast.info('注册');
      } else this.$toast.warning('未注册');
    },
    checkEmail() {
      // console.log(value);
      if (this.isEmail) {
        this.errorEmailMsg = '';
      } else {
        this.errorEmailMsg = '邮箱格式不正确';
      }
    },
    checkVCode() {
      if (this.isVCode) {
        this.errorVCodeMsg = '';
      } else {
        this.errorVCodeMsg = '验证码为6位数字';
      }
    },
    checkPassword() {
      if (this.isPassword) {
        this.errorPasswordMsg = '';
      } else {
        this.errorPasswordMsg = '密码必须为6-10位';
      }
    },
  },

  computed: {
    isEmail() {
      // 根据email值的变化返回bool值
      const emailReg = /^([A-Za-z0-9_\-\.])+\@([A-Za-z0-9_\-\.])+\.([A-Za-z]{2,4})$/;
      if (emailReg.test(this.email)) {
        // 邮箱格式正确为true，错误为false
        this.errorEmailMsg = ''; // 邮箱格式正确时，清除错误提示
        return true;
      }
      return false;
    },
    isVCode() {
      // 根据verifyCode值的变化返回bool值
      const codeReg = /^[0-9]{6}$/;
      if (codeReg.test(this.verifyCode)) {
        // 判断6位数字
        this.errorVCodeMsg = ''; // 验证码格式正确时，清除错误提示
        return true;
      }
      // this.errorVCodeMsg = "验证码为6位数字";
      return false;
    },
    isPassword() {
      // 根据输入密码password返回返回bool值
      if (this.password) {
        if (this.password.length >= 6 && this.password.length <= 10) {
          this.errorPasswordMsg = ''; // 密码格式正确时，清除错误提示
          return true;
        }
        this.errorPasswordMsg = '密码必须为6-10位';
        return false;
      }
      return false;
    },
  },
  created() {
    // this.tableData = this.tableData1[0]
  },
};
</script>

<style lang="less" scoped>
.box {
  .left-box {
    display: inline-block;
    width: calc(100% - 88px);
  }
  .right-box {
    display: inline-block;
    // border: 1px solid #ccc;
    width: 88px;
    text-align: center;
  }

  .register-btn {
    padding: 4%;
  }
}
@media screen and (min-width: 300px) and (max-width: 380px) {
  .box {
    padding: 2%;
    // width: 98%;
    min-width: 320px;
  }
}
@media screen and (min-width: 381px) {
  .box {
    width: 380px;
    border: 1px solid rgb(204, 219, 235);
    margin: 0 auto;
  }
}

</style>

```

> App.vue  
```vue
<template>
  <div id="app">
    <div id="nav">
      <router-link to="/">Home</router-link> |
      <router-link to="/login">Login</router-link> |
      <router-link to="/register">Register</router-link>
    </div>
    <router-view/>
  </div>
</template>
```

> router.js  
```javascript
import Vue from 'vue';
import Router from 'vue-router';
import Home from './views/Home.vue';
import Login from './views/Login.vue';

Vue.use(Router);

export default new Router({
  routes: [
    {
      path: '/',
      name: 'home',
      component: Home,
    },
    {
      path: '/login',
      name: 'login',
      component: Login,
    },
    {
      path: '/register',
      name: 'register',
      // route level code-splitting
      // this generates a separate chunk (about.[hash].js) for this route
      // which is lazy-loaded when the route is visited.
      component: () => import(/* webpackChunkName: "about" */ './views/Register.vue'),
    },
  ],
});
```
