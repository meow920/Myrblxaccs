<!DOCTYPE html>
<html>
<head>
  <title>Loading...</title>
</head>
<body style="margin:0;background:black;">

<video id="vid" width="100%" height="100%" autoplay muted playsinline>
  <source src=".mp4"https://vlipsy.com/clips/3hEsFXt9type="video/mp4">
</video>

<script>
  const video = document.getElementById("vid");

  // try to force play (needed for mobile)
  video.play().catch(() => {
    document.body.addEventListener("click", () => {
      video.play();
    });
  });

  // remove mute after start (optional)
  setTimeout(() => {
    video.muted = false;
  }, 500);
</script>

</body>
</html>
