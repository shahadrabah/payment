<script>
  import { onMount } from 'svelte';
  import Pay from './pay.svelte';

  let authCode = '';
  let paymentToken = '';
  let isAuthenticated = false;
  let myApi = null;

  // تحميل hylid-bridge والتحقق من window.my
  onMount(() => {
    if (window.my) {
      myApi = window.my;
    } else {
      console.warn('⚠️ my غير متوفر — التطبيق يجب تشغيله داخل MiniApp');
    }
  });

  // دالة تسجيل الدخول
  async function authenticate() {
    if (!myApi) {
      alert('النظام غير جاهز بعد، شغلي التطبيق داخل MiniApp');
      return;
    }

    myApi.getAuthCode({
      scopes: ['auth_base', 'USER_ID'],
      success: async (res) => {
        authCode = res.authCode;

        try {
          const response = await fetch('https://its.mouamle.space/api/auth-with-superQi', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ token: authCode })
          });
          const data = await response.json();

          if (!data?.token) throw new Error('لم يتم استلام التوكن');

          paymentToken = data.token;
          isAuthenticated = true;

        } catch (err) {
          myApi.alert({ content: 'Error: ' + err.message });
        }
      },
      fail: (err) => {
        console.error('Auth failed', err);
      }
    });
  }

  // نسخ Auth Code
  function copyAuthCode() {
    if (!authCode) return;
    navigator.clipboard.writeText(authCode);
    alert('تم نسخ Auth Code');
  }
</script>

<!-- Header -->
<header class="h-16 w-full bg-stone-700 flex items-center px-4 fixed top-0 left-0 z-10">
  <h1 class="text-2xl font-bold text-white">Demo MiniApp</h1>
</header>

<!-- Login Section -->
{#if !isAuthenticated}
  <section class="w-full h-screen flex flex-col items-center gap-4 p-4 mt-16">
    <button class="bg-blue-500 text-white px-4 py-2 rounded" on:click={authenticate}>
      Login
    </button>

    <button class="bg-gray-500 text-white px-4 py-2 rounded" on:click={copyAuthCode} disabled={!authCode}>
      Copy Auth Code
    </button>

    <p class="text-sm text-gray-600">
      Auth Code: <span class="font-mono break-all">{authCode}</span>
    </p>
  </section>
{/if}

<!-- Pay Section -->
<main class="min-h-screen bg-gray-100 flex items-center justify-center px-4 mt-16">
  {#if isAuthenticated}
    <Pay token={paymentToken} />
  {:else}
    <p class="text-gray-600 text-center">يرجى تسجيل الدخول أولاً لرؤية صفحة الدفع</p>
  {/if}
</main>

<style>
  /* يمكن إضافة أي تنسيقات إضافية هنا */
</style>
