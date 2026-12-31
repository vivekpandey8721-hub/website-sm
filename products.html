/* SM Optic Labs: site script, no libraries */
(() => {
  "use strict";
  const one = (q, el = document) => el.querySelector(q);
  const all = (q, el = document) => Array.from(el.querySelectorAll(q));
  const still = matchMedia("(prefers-reduced-motion: reduce)").matches;

  // Foil colours shift with the pointer, or with scrolling on touch screens
  if (!still) {
    const tilt = (x, y) => {
      document.documentElement.style.setProperty("--x", x + "%");
      document.documentElement.style.setProperty("--y", y + "%");
    };
    addEventListener("pointermove", e => tilt(e.clientX / innerWidth * 100, e.clientY / innerHeight * 100), { passive: true });
    addEventListener("scroll", () => tilt(scrollY / 8 % 100, scrollY / 12 % 100), { passive: true });
  }

  // India time and footer year
  const clock = one("#dateTime");
  const format = new Intl.DateTimeFormat("en-IN", { timeZone: "Asia/Kolkata", weekday: "short", day: "numeric", month: "short", hour: "numeric", minute: "2-digit" });
  const tick = () => { if (clock) clock.textContent = format.format(new Date()) + " IST"; };
  tick();
  setInterval(tick, 15000);
  const year = one("#year");
  if (year) year.textContent = new Date().getFullYear();

  // Mobile menu
  const button = one("#menuToggle"), menu = one("#navbar");
  const setMenu = open => {
    menu.classList.toggle("open", open);
    button.setAttribute("aria-expanded", open);
  };
  if (button && menu) {
    button.addEventListener("click", () => setMenu(!menu.classList.contains("open")));
    menu.addEventListener("click", e => { if (e.target.closest("a")) setMenu(false); });
    addEventListener("keydown", e => { if (e.key === "Escape") setMenu(false); });
  }

  // Slideshows
  [[".hero-slide", ".dot"], [".about-slide", ".about-dot"]].forEach(([slideName, dotName]) => {
    const slides = all(slideName), dots = all(dotName);
    if (!slides.length) return;
    let current = 0, timer;
    const show = next => {
      current = next % slides.length;
      const slide = slides[current];
      if (slide.dataset.bg) slide.style.backgroundImage = `url("${slide.dataset.bg}")`;
      slides.forEach((s, i) => s.classList.toggle("active", i === current));
      dots.forEach((d, i) => d.classList.toggle("active", i === current));
    };
    const play = () => {
      clearInterval(timer);
      if (!still) timer = setInterval(() => { if (!document.hidden) show(current + 1); }, 5500);
    };
    dots.forEach((dot, i) => dot.addEventListener("click", () => { show(i); play(); }));
    play();
  });

  // Product galleries with full-screen view
  const zoom = document.createElement("dialog");
  zoom.className = "zoom";
  const large = new Image();
  zoom.append(large);
  document.body.append(zoom);
  zoom.addEventListener("click", () => zoom.close());

  const pressable = (el, action) => {
    el.tabIndex = 0;
    el.setAttribute("role", "button");
    el.addEventListener("click", action);
    el.addEventListener("keydown", e => {
      if (e.key === "Enter" || e.key === " ") { e.preventDefault(); action(); }
    });
  };

  all(".detail-gallery").forEach(gallery => {
    const main = one(".main-image img", gallery), strip = one(".thumbnail-grid", gallery);
    const first = main.cloneNode();
    first.removeAttribute("id");
    strip.prepend(first);
    const thumbs = all("img", strip);
    const pick = chosen => {
      main.src = chosen.src;
      thumbs.forEach(t => t.setAttribute("aria-pressed", t === chosen));
    };
    thumbs.forEach(t => pressable(t, () => pick(t)));
    first.setAttribute("aria-pressed", "true");
    pressable(main, () => {
      large.src = main.src;
      large.alt = main.alt;
      zoom.showModal();
    });
  });

  const wanted = new URLSearchParams(location.search).get("product");
  if (wanted) document.getElementById(wanted)?.scrollIntoView();

  // Enquiry form: prepares an email in the visitor's own email app
  const form = one("#contactForm");
  form?.addEventListener("submit", e => {
    e.preventDefault();
    const data = new FormData(form);
    const text = ["name", "phone", "email", "product", "message"]
      .map(key => `${key}: ${data.get(key) || "not given"}`).join("\n");
    location.href = `mailto:smopticlabs@gmail.com?subject=${encodeURIComponent("Website enquiry")}&body=${encodeURIComponent(text)}`;
    one("#formStatus").textContent = "Press Send in your email app to finish. If it did not open, write to smopticlabs@gmail.com.";
  });
})();
