# LabelCheck-2
Aplicación web para la verificación y control del etiquetado de productos alimenticios. Permite realizar inspecciones, identificar incumplimientos, generar resultados y llevar un historial de revisiones para apoyar el control de calidad en la industria alimentaria.
import { createFileRoute } from "@tanstack/react-router";
import logo from "@/assets/logo-labelcheck-escudo-final.png";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Bienvenido · LabelCheck" },
      { name: "description", content: "LabelCheck te ayuda a verificar en la línea que cada etiqueta cumpla la Resolución 5109 de 2005 antes de liberar el producto a bodega." },
      { property: "og:title", content: "LabelCheck" },
      { property: "og:description", content: "Verificación de rotulado conforme a la Resolución 5109 de 2005, con registro de cada lote." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const pasos = [
  { n: "01", t: "Revisa la etiqueta", d: "Recorre la lista de chequeo punto por punto: nombre, lote, fecha de vencimiento, contenido neto, ingredientes y registro sanitario." },
  { n: "02", t: "Marca lo que falla", d: "Si algo no cumple la norma, LabelCheck te indica qué corregir antes de dejar pasar el producto." },
  { n: "03", t: "Libera con respaldo", d: "Registra el lote, guarda el historial y deja trazabilidad de cada decisión." },
];

function Index() {
  return (
    <main className="min-h-screen bg-slate-950 text-white">
      <div className="h-2 bg-amber-500" />
      <section className="mx-auto max-w-5xl px-6 py-16 sm:py-24">
        <img
          src={logo}
          width={824}
          height={614}
          alt="Logo de LabelCheck: un escudo de seguridad con forma de etiqueta y una marca de verificación al centro"
          className="h-32 w-auto sm:h-40"
        />
        <p className="mt-8 text-sm font-bold uppercase tracking-[0.2em] text-amber-400">Resolución 5109 de 2005</p>
        <h1 className="mt-4 text-4xl font-black leading-tight sm:text-6xl">
          Bienvenido a LabelCheck
        </h1>
        <p className="mt-6 max-w-2xl text-lg text-slate-300">
          Esta herramienta te ayuda a verificar, en la línea, que cada etiqueta cumpla la norma
          antes de que el producto pase a bodega. Si encuentras una etiqueta mala, aquí sabrás
          exactamente qué falla y cómo dejar registro.
        </p>
        <a
          href="/verificacion.html"
          className="mt-10 inline-flex items-center gap-3 rounded-xl bg-amber-500 px-8 py-4 text-lg font-extrabold text-slate-950 shadow-lg transition hover:bg-amber-400 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-amber-300"
        >
          Iniciar verificación →
        </a>

        <div className="mt-20 grid gap-6 sm:grid-cols-3">
          {pasos.map((p) => (
            <div key={p.n} className="rounded-2xl border border-slate-800 bg-slate-900 p-6">
              <span className="text-3xl font-black text-amber-500">{p.n}</span>
              <h2 className="mt-3 text-xl font-bold">{p.t}</h2>
              <p className="mt-2 text-sm text-slate-400">{p.d}</p>
            </div>
          ))}
        </div>

        <p className="mt-16 border-t border-slate-800 pt-6 text-sm text-slate-500">
          Ningún producto con rotulado incorrecto debe salir a bodega. Ante la duda, detén el lote y consulta a calidad.
        </p>
      </section>
    </main>
  );
}
