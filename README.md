<script>
  window.addEventListener("DOMContentLoaded", () => {
    try {
      const hCanvas = document.getElementById("heartsCanvas");
      const hCtx = hCanvas && hCanvas.getContext ? hCanvas.getContext("2d") : null;
      let hearts = [];

      function resizeHearts() {
        if (!hCanvas || !hCtx) return;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        hCanvas.width = window.innerWidth * dpr;
        hCanvas.height = window.innerHeight * dpr;
        hCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      function initHearts() {
        hearts = Array.from({ length: 24 }, () => ({
          x: Math.random() * window.innerWidth,
          y: Math.random() * window.innerHeight,
          size: 8 + Math.random() * 11,
          speedY: 0.35 + Math.random() * 0.7,
          drift: (Math.random() - 0.5) * 0.45,
          phase: Math.random() * Math.PI * 2,
          color: Math.random() > 0.35 ? "rgba(255, 79, 163, 0.32)" : "rgba(246, 201, 107, 0.28)"
        }));
      }

      function drawHeart(x, y, s, color) {
        if (!hCtx) return;
        hCtx.save();
        hCtx.translate(x, y);
        hCtx.fillStyle = color;
        hCtx.beginPath();
        hCtx.moveTo(0, s * 0.35);
        hCtx.bezierCurveTo(-s * 0.6, -s * 0.2, -s * 1.1, s * 0.45, 0, s * 1.1);
        hCtx.bezierCurveTo(s * 1.1, s * 0.45, s * 0.6, -s * 0.2, 0, s * 0.35);
        hCtx.fill();
        hCtx.restore();
      }

      function animateHearts() {
        if (hCtx) {
          hCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
          for (const h of hearts) {
            h.y -= h.speedY;
            h.x += Math.sin(h.phase) * 0.35 + h.drift;
            h.phase += 0.02;
            if (h.y < -30) {
              h.y = window.innerHeight + 20;
              h.x = Math.random() * window.innerWidth;
            }
            drawHeart(h.x, h.y, h.size, h.color);
          }
        }
        requestAnimationFrame(animateHearts);
      }

      resizeHearts();
      initHearts();
      animateHearts();
      window.addEventListener("resize", resizeHearts);

      function spawnBurst(x, y) {
        const icons = ["❣️", "💗", "✨", "🤍"];
        for (let i = 0; i < 8; i++) {
          const el = document.createElement("span");
          el.className = "spark";
          el.textContent = icons[i % icons.length];
          el.style.left = (x || window.innerWidth / 2) + "px";
          el.style.top = (y || window.innerHeight / 2) + "px";
          const angle = (Math.PI * 2 * i) / 8;
          const dist = 42 + Math.random() * 48;
          el.style.setProperty("--dx", Math.cos(angle) * dist + "px");
          el.style.setProperty("--dy", Math.sin(angle) * dist + "px");
          document.body.appendChild(el);
          setTimeout(() => el.remove(), 1200);
        }
      }

      const buddyLines = [
        "هلا والله بسناء وش هالزيارة الحلوة 😂",
        "لا تسحبين على الصفحات باقي أشياء.",
        "ترى سند تعب وهو يسوي هالهدية لا تفضحينه 😂",
        "هذي الصفحة أحبها لا تفوتينها.",
        "باقي المفاجأة الأخيرة اصبري شوي.",
        "وصلنا للنهاية بس لا تستعجلين."
      ];
      const buddyMsg = document.getElementById("buddyMsg");
      const buddyAvatar = document.getElementById("buddyAvatar");

      function updateBuddyForPage(idx) {
        if (!buddyMsg) return;
        const lineIdx = Math.min(Math.floor((idx / 10) * buddyLines.length), buddyLines.length - 1);
        buddyMsg.textContent = buddyLines[lineIdx];
      }

      buddyAvatar?.addEventListener("click", (e) => {
        if (buddyMsg) buddyMsg.textContent = buddyLines[Math.floor(Math.random() * buddyLines.length)];
        spawnBurst(e.clientX, e.clientY);
      });

      const entryScreen = document.getElementById("entryScreen");
      const stageWrap = document.getElementById("stageWrap");
      const cards = Array.from(document.querySelectorAll(".page-card"));
      const dotsWrap = document.getElementById("dots");
      const counter = document.getElementById("pageCounter");
      const prevBtn = document.getElementById("prevBtn");
      const nextBtn = document.getElementById("nextBtn");
      let current = 0;

      if (dotsWrap) {
        cards.forEach((_, i) => {
          const d = document.createElement("button");
          d.type = "button";
          d.className = "dot" + (i === 0 ? " active" : "");
          d.addEventListener("click", () => goTo(i));
          dotsWrap.appendChild(d);
        });
      }

      function renderStack() {
        cards.forEach((card, i) => {
          const diff = i - current;
          if (diff === 0) {
            card.style.opacity = "1";
            card.style.pointerEvents = "auto";
            card.style.transform = "translate3d(0, 0, 0) scale(1)";
            card.style.zIndex = "10";
          } else if (diff < 0) {
            card.style.opacity = "0";
            card.style.pointerEvents = "none";
            card.style.transform = "translate3d(70px, 0, -120px) scale(0.92)";
            card.style.zIndex = "1";
          } else {
            card.style.opacity = diff === 1 ? "0.28" : "0";
            card.style.pointerEvents = "none";
            card.style.transform = `translate3d(${-20 * diff}px, ${10 * diff}px, ${-70 * diff}px) scale(${1 - 0.05 * diff})`;
            card.style.zIndex = String(10 - diff);
          }
        });
        if (dotsWrap) {
          Array.from(dotsWrap.children).forEach((d, i) => d.classList.toggle("active", i === current));
        }
        if (counter) counter.textContent = `${current + 1} / ${cards.length}`;
        if (prevBtn) {
          prevBtn.disabled = current === 0;
          prevBtn.style.opacity = current === 0 ? "0.4" : "1";
        }
        if (nextBtn) nextBtn.textContent = current === cards.length - 1 ? "العودة للبداية" : "التالية ←";
        updateBuddyForPage(current);
      }

      function goTo(i) {
        current = Math.max(0, Math.min(cards.length - 1, i));
        renderStack();
      }

      document.getElementById("enterBtn")?.addEventListener("click", (e) => {
        spawnBurst(e.clientX, e.clientY);
        entryScreen?.classList.add("hidden");
        stageWrap?.classList.remove("hidden");
        renderStack();
      });

      prevBtn?.addEventListener("click", () => goTo(current - 1));
      nextBtn?.addEventListener("click", () => goTo(current === cards.length - 1 ? 0 : current + 1));

      function updateCountdown() {
        const diff = Math.max(0, new Date("2027-01-01T00:00:00+03:00").getTime() - Date.now());
        const set = (id, v) => { const el = document.getElementById(id); if (el) el.textContent = String(v).padStart(2, "0"); };
        set("cdD", Math.floor(diff / 86400000));
        set("cdH", Math.floor((diff % 86400000) / 3600000));
        set("cdM", Math.floor((diff % 3600000) / 60000));
        set("cdS", Math.floor((diff % 60000) / 1000));
      }
      updateCountdown();
      setInterval(updateCountdown, 1000);

      const bindQuiz = (sel, replyId) => {
        const opts = document.querySelectorAll(sel);
        opts.forEach((btn) => btn.addEventListener("click", (e) => {
          opts.forEach((b) => b.classList.remove("picked"));
          btn.classList.add("picked");
          document.getElementById(replyId)?.classList.remove("hidden");
          spawnBurst(e.clientX, e.clientY);
        }));
      };
      bindQuiz("#q1Opts .quiz-opt", "q1Reply");
      bindQuiz("#q2Opts .quiz-opt", "q2Reply");

      document.getElementById("charityBtn")?.addEventListener("click", (e) => {
        document.getElementById("charityHidden")?.classList.remove("hidden");
        spawnBurst(e.clientX, e.clientY);
      });

      const fiveMessages = [
        "ترى وجودك غالي حتى لو ما قلتها كل يوم.",
        "أفرح لفرحتك حتى لو كانت بأبسط الأشياء.",
        "أتمنى أشوفك دايم بالمكان اللي تستحقينه.",
        "لا تصغّرين من إنجازاتك مهما كانت بسيطة.",
        "مهما كبرت الأيام وتغيرت أشياء كثيرة، تبقين أختي ولك مكانك."
      ];
      let msgIdx = 0;
      document.getElementById("deckCard")?.addEventListener("click", (e) => {
        const deckCard = document.getElementById("deckCard");
        const deckCount = document.getElementById("deckCount");
        if (deckCard) deckCard.textContent = fiveMessages[msgIdx];
        msgIdx = (msgIdx + 1) % fiveMessages.length;
        if (deckCount) deckCount.textContent = `اضغطي على البطاقة للتقليب (${msgIdx === 0 ? 5 : msgIdx} / 5)`;
        spawnBurst(e.clientX, e.clientY);
      });

      document.querySelectorAll(".mood-btn").forEach((btn) => btn.addEventListener("click", (e) => {
        const out = document.getElementById("moodOut");
        if (out) out.textContent = btn.dataset.msg || "";
        spawnBurst(e.clientX, e.clientY);
      }));

      document.getElementById("envelope")?.addEventListener("click", (e) => {
        e.currentTarget.classList.add("open");
        document.getElementById("envHint")?.classList.add("hidden");
        document.getElementById("finalLetter")?.classList.remove("hidden");
        spawnBurst(e.clientX, e.clientY);
      });
    } catch (err) {
      console.error(err);
    }
  });
</script>
