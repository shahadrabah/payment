<script>
  export let token = ''; // التوكن القادم من App.svelte

  // دالة الدفع
    export async function pay() {
    const myApi = window.my;
    if (!myApi) return alert('بيئة الدفع غير جاهزة، شغلي التطبيق داخل MiniApp');
    if (!token) return myApi.alert({ content: 'لا يوجد توكن صالح، أعد تسجيل الدخول.' });

    try {
      const res = await fetch('https://its.mouamle.space/api/payment', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', Authorization: token }
      });
      const data = await res.json();

      if (!data?.url) return myApi.alert({ content: 'لم نحصل على رابط الدفع من السيرفر.' });

      myApi.tradePay({
        paymentUrl: data.url,
        success: () => myApi.alert({ content: 'Payment successful' }),
        fail: () => myApi.alert({ content: 'Payment failed' })
      });

    } catch {
      myApi.alert({ content: 'Payment failed' });
    }
  }

  // دالة مسح QR
  function showQR() {
    const myApi = window.my;
    if (!myApi) return alert('بيئة الـ MiniApp غير جاهزة');

    myApi.scan({
      type: 'qr',
      success: (res) => {
        myApi.alert({ content: 'Scanned QR: ' + res.code });
        if (res.code?.startsWith('http')) window.location.href = res.code;
      },
      fail: (err) => myApi.alert({ content: 'Scan failed: ' + JSON.stringify(err) })
    });
  }
</script>

<main class="min-h-screen bg-gray-100 flex flex-col items-center justify-center gap-6 px-4">
  <button
    class="bg-blue-600 text-white py-2 px-6 rounded-lg font-semibold hover:bg-blue-700 transition"
    on:click={pay}
  >
    ادفع الآن
  </button>

  <button
    class="bg-green-600 text-white py-2 px-6 rounded-lg font-semibold hover:bg-green-700 transition"
    on:click={showQR}
  >
    مسح QR
  </button>
</main>

<style>
  /* تنسيقات بسيطة للزرين */
  button {
    cursor: pointer;
  }
</style>
