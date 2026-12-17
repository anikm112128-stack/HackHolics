// HackHolics — script.js
(function () {
  "use strict";

  // Auto year
  document.getElementById("year").textContent = new Date().getFullYear();

  // Mobile menu
  const menu = document.querySelector(".menu");
  const nav = document.getElementById("nav");
  menu.addEventListener("click", () => {
    const open = menu.getAttribute("aria-expanded") === "true";
    menu.setAttribute("aria-expanded", String(!open));
    nav.classList.toggle("open", !open);
  });
  nav.querySelectorAll("a").forEach((link) =>
    link.addEventListener("click", () => {
      nav.classList.remove("open");
      menu.setAttribute("aria-expanded", "false");
    })
  );

  // Header border on scroll
  const header = document.querySelector(".header");
  addEventListener("scroll", () => {
    header.classList.toggle("scrolled", scrollY > 10);
  }, { passive: true });

  // Scroll reveal
  const revealObserver = new IntersectionObserver(
    (entries) => entries.forEach((e) => {
      if (e.isIntersecting) {
        e.target.classList.add("visible");
        revealObserver.unobserve(e.target);
      }
    }),
    { threshold: 0.12 }
  );
  document.querySelectorAll(".reveal").forEach((el) => revealObserver.observe(el));

  // Animated counters
  const countObserver = new IntersectionObserver(
    (entries) => entries.forEach((e) => {
      if (!e.isIntersecting) return;
      const el = e.target;
      const target = +el.dataset.count;
      const pad = +(el.dataset.pad || 0);
      const start = performance.now(), duration = 900;
      (function tick(now) {
        const p = Math.min((now - start) / duration, 1);
        el.textContent = String(Math.round(target * p)).padStart(pad, "0");
        if (p < 1) requestAnimationFrame(tick);
      })(start);
      countObserver.unobserve(el);
    }),
    { threshold: 0.6 }
  );
  document.querySelectorAll("[data-count]").forEach((el) => countObserver.observe(el));

  // Active nav link
  const sections = ["about", "team", "journey"].map((id) => document.getElementById(id));
  const navLinks = nav.querySelectorAll("a");
  const sectionObserver = new IntersectionObserver(
    (entries) => entries.forEach((e) => {
      if (e.isIntersecting) {
        navLinks.forEach((l) =>
          l.classList.toggle("active", l.getAttribute("href") === "#" + e.target.id)
        );
      }
    }),
    { rootMargin: "-40% 0px -55% 0px" }
  );
  sections.forEach((s) => s && sectionObserver.observe(s));

  // Event filter: all / achievement / participation
  const filterBtns = document.querySelectorAll(".filter-btn");
  const filterable = document.querySelectorAll("[data-type]");
  filterBtns.forEach((btn) =>
    btn.addEventListener("click", () => {
      filterBtns.forEach((b) => b.classList.remove("active"));
      btn.classList.add("active");
      const f = btn.dataset.filter;
      filterable.forEach((el) => {
        // "participation" shows the full list; "achievement" shows only Top 10 items
        const show = f === "all" || el.dataset.type === f ||
                     (f === "participation" && el.classList.contains("event"));
        el.classList.toggle("hidden", !show);
      });
    })
  );
})();
