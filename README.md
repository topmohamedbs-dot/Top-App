<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Top App</title>
<style>
  body { font-family: Arial, sans-serif; background: #fff; margin:0; padding:0; }
  header { background: #007BFF; color: white; padding: 15px; text-align:center; }
  h1 { margin:0; }
  .container { padding: 15px; }
  .apps-grid { display: flex; flex-wrap: wrap; gap: 10px; }
  .app { flex: 1 1 calc(50% - 10px); border:1px solid #ddd; padding:10px; border-radius:5px; box-sizing: border-box; }
  .app img { max-width:100%; border-radius:5px; cursor: pointer; }
  .app h2 { margin:5px 0; color:#007BFF; }
  .app p { margin:5px 0; }
  .btn { display:inline-block; padding:8px 15px; background:#28a745; color:white; text-decoration:none; border-radius:5px; cursor:pointer; }
  .btn.delete { background:#dc3545; margin-left:10px; }
  .control { background:#f0f0f0; padding:15px; margin-top:20px; border-radius:5px; }
  .control input, .control textarea { width:100%; margin-bottom:10px; padding:8px; border-radius:5px; border:1px solid #ccc; }
  .control button { padding:10px 15px; background:#28a745; color:white; border:none; border-radius:5px; cursor:pointer; }
</style>
</head>
<body>

<header>
  <h1>Top App</h1>
</header>

<div class="container apps-grid" id="appList">
  <!-- التطبيقات هتظهر هنا -->
</div>

<div class="container control">
  <h2>إضافة تطبيق جديد</h2>
  <input type="text" id="appName" placeholder="اسم التطبيق">
  <input type="file" id="appImageFile" accept="image/*">
  <textarea id="appDesc" placeholder="وصف التطبيق"></textarea>
  <input type="text" id="appLink" placeholder="رابط التحميل الرسمي">
  <button onclick="addApp()">إضافة التطبيق</button>
</div>

<script>
  let apps = [
    {name:'Hamotunnel Plus', image:'https://play-lh.googleusercontent.com/U7p2xT7EYYiNXc6oZpMkr3Y0y9osYsv_xx6k4MCxNgp3tXX9R4-1Lp3wHR6iI81MavI', desc:'تطبيق Hamotunnel Plus', link:'https://play.google.com/store/apps/details?id=org.hamotunnelplus.xyz'},
    {name:'Instagram', image:'https://upload.wikimedia.org/wikipedia/commons/e/e7/Instagram_logo_2016.svg', desc:'تطبيق مشاركة الصور والفيديو', link:'https://play.google.com/store/apps/details?id=com.instagram.android'},
    {name:'TikTok', image:'https://upload.wikimedia.org/wikipedia/en/6/69/TikTok_logo.svg', desc:'تطبيق فيديوهات قصيرة', link:'https://play.google.com/store/apps/details?id=com.zhiliaoapp.musically'},
    {name:'Snapchat', image:'https://upload.wikimedia.org/wikipedia/en/a/ad/Snapchat_logo.svg', desc:'تطبيق تواصل بالصور والفيديو', link:'https://play.google.com/store/apps/details?id=com.snapchat.android'},
    {name:'Google Maps', image:'https://upload.wikimedia.org/wikipedia/commons/6/6e/Google_Maps_Logo.svg', desc:'تطبيق خرائط وملاحة', link:'https://play.google.com/store/apps/details?id=com.google.android.apps.maps'},
    {name:'YouTube', image:'https://upload.wikimedia.org/wikipedia/commons/b/b8/YouTube_Logo_2017.svg', desc:'تطبيق مشاركة الفيديو', link:'https://play.google.com/store/apps/details?id=com.google.android.youtube'}
  ];

  function renderApps() {
    const appList = document.getElementById('appList');
    appList.innerHTML = '';
    apps.forEach((app, index) => {
      const appDiv = document.createElement('div');
      appDiv.className = 'app';
      appDiv.innerHTML = `
        <img src="${app.image}" alt="${app.name}">
        <h2>${app.name}</h2>
        <p>${app.desc}</p>
        <a class="btn" href="${app.link}" target="_blank">تحميل التطبيق</a>
        <button class="btn delete" onclick="deleteApp(${index})">حذف التطبيق</button>
      `;
      appList.appendChild(appDiv);
    });
  }

  function addApp() {
    const name = document.getElementById('appName').value;
    const imageFile = document.getElementById('appImageFile').files[0];
    const desc = document.getElementById('appDesc').value;
    const link = document.getElementById('appLink').value;

    if(name && imageFile && desc && link){
      const reader = new FileReader();
      reader.onload = function(e) {
        apps.push({name, image:e.target.result, desc, link});
        renderApps();
        document.getElementById('appName').value='';
        document.getElementById('appImageFile').value='';
        document.getElementById('appDesc').value='';
        document.getElementById('appLink').value='';
      }
      reader.readAsDataURL(imageFile);
    } else {
      alert('من فضلك املأ جميع الحقول واختر صورة');
    }
  }

  function deleteApp(index) {
    apps.splice(index, 1);
    renderApps();
  }

  renderApps();
</script>

</body>
</html>
