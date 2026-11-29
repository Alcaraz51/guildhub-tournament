
import React, { useState } from "react";

const initialTournaments = [
  {
    id: 1,
    name: "GuildHub Open Cup #01",
    game: "Free Fire",
    mode: "Squad",
    slots: 48,
    filled: 32,
    date: "30 November 2026",
    status: "Pendaftaran Dibuka",
    prize: "Hadiah diumumkan panitia"
  },
  {
    id: 2,
    name: "Solo Clash Weekend",
    game: "Free Fire",
    mode: "Solo",
    slots: 50,
    filled: 21,
    date: "5 Desember 2026",
    status: "Segera Dibuka",
    prize: "Hadiah diumumkan panitia"
  }
];

export default function App() {
  const [tournaments, setTournaments] = useState(initialTournaments);
  const [page, setPage] = useState("home");
  const [selected, setSelected] = useState(null);
  const [mode, setMode] = useState("Squad");
  const [nickname, setNickname] = useState("");
  const [uid, setUid] = useState("");
  const [team, setTeam] = useState("");
  const [message, setMessage] = useState("");

  const [newName, setNewName] = useState("");
  const [newMode, setNewMode] = useState("Squad");
  const [newSlots, setNewSlots] = useState(48);

  function register(e) {
    e.preventDefault();

    if (!nickname.trim() || !uid.trim()) return;

    setMessage("Pendaftaran demo berhasil dicatat di sesi ini!");
    setNickname("");
    setUid("");
    setTeam("");
    setPage("home");
  }

  function createTournament(e) {
    e.preventDefault();

    if (!newName.trim()) return;

    const tournament = {
      id: Date.now(),
      name: newName,
      game: "Free Fire",
      mode: newMode,
      slots: Number(newSlots),
      filled: 0,
      date: "Jadwal ditentukan panitia",
      status: "Pendaftaran Dibuka",
      prize: "Hadiah diumumkan panitia"
    };

    setTournaments([tournament, ...tournaments]);
    setNewName("");
    setMessage("Turnamen berhasil ditambahkan dalam demo!");
    setPage("home");
  }

  return (
    <div className="app">
      <header className="navbar">
        <div className="logo">GUILD<span>HUB</span></div>

        <nav>
          <button onClick={() => setPage("home")}>Turnamen</button>
          <button onClick={() => setPage("create")}>Buat Turnamen</button>
          <button onClick={() => setPage("guide")}>Panduan</button>
        </nav>
      </header>

      <section className="hero">
        <div className="hero-label">COMPETE • CONNECT • CONQUER</div>
        <h1>YOUR NEXT<br /><span>VICTORY</span><br />STARTS HERE.</h1>
        <p>
          Temukan turnamen esports komunitas.
          Daftarkan tim dan buktikan kemampuanmu.
        </p>
        <button className="primary" onClick={() => setPage("home")}>
          JELAJAHI TURNAMEN ↗
        </button>
      </section>

      {message && (
        <div className="notice" onClick={() => setMessage("")}>
          {message} ✕
        </div>
      )}

      {page === "home" && (
        <section className="content">
          <div className="section-title">
            <div>
              <small>LIVE COMPETITION</small>
              <h2>Turnamen Pilihan</h2>
            </div>
            <span>{tournaments.length} Turnamen</span>
          </div>

          <div className="cards">
            {tournaments.map((t) => (
              <article className="card" key={t.id}>
                <div className="cover">
                  <span>⚔</span>
                  <strong>FREE FIRE</strong>
                </div>

                <div className="card-body">
                  <small className="status">{t.status}</small>
                  <h3>{t.name}</h3>
                  <p>{t.game} • {t.mode}</p>

                  <div className="details">
                    <span>♙ {t.filled}/{t.slots} Peserta</span>
                    <span>◷ {t.date}</span>
                  </div>

                  <p>{t.prize}</p>

                  <button
                    className="outline"
                    onClick={() => {
                      setSelected(t);
                      setMode(t.mode);
                      setPage("register");
                    }}
                  >
                    DAFTAR SEKARANG →
                  </button>
                </div>
              </article>
            ))}
          </div>
        </section>
      )}

      {page === "register" && selected && (
        <section className="content form-panel">
          <small>PENDAFTARAN TURNAMEN</small>
          <h2>{selected.name}</h2>
          <p>{selected.game} • {selected.mode}</p>

          <form onSubmit={register}>
            <label>Nickname dalam game</label>
            <input
              value={nickname}
              onChange={(e) => setNickname(e.target.value)}
              placeholder="Masukkan nickname"
              required
            />

            <label>Free Fire UID</label>
            <input
              value={uid}
              onChange={(e) => setUid(e.target.value)}
              placeholder="Masukkan UID"
              required
            />

            {selected.mode !== "Solo" && (
              <>
                <label>Nama tim</label>
                <input
                  value={team}
                  onChange={(e) => setTeam(e.target.value)}
                  placeholder="Masukkan nama tim"
                />
              </>
            )}

            <button className="primary">KIRIM PENDAFTARAN</button>
          </form>
          <p className="muted">
            Jangan pernah memberikan password akun game.
          </p>
          <button className="back" onClick={() => setPage("home")}>
            ← Kembali
          </button>
        </section>
      )}

      {page === "create" && (
        <section className="content form-panel">
          <small>ORGANIZER PANEL · DEMO</small>
          <h2>Buat Turnamen</h2>
          <p className="muted">
            Form ini masih berupa demo lokal. Belum dipublikasikan ke pemain lain.
          </p>

          <form onSubmit={createTournament}>
            <label>Nama turnamen</label>
            <input
              value={newName}
              onChange={(e) => setNewName(e.target.value)}
              placeholder="GuildHub Championship"
              required
            />

            <label>Format pertandingan</label>
            <select
              value={newMode}
              onChange={(e) => setNewMode(e.target.value)}
            >
              <option>Solo</option>
              <option>Duo</option>
              <option>Squad</option>
            </select>

            <label>Jumlah slot peserta</label>
            <input
              type="number"
              min="2"
              max="100"
              value={newSlots}
              onChange={(e) => setNewSlots(e.target.value)}
            />

            <button className="primary">BUAT TURNAMEN</button>
          </form>
        </section>
      )}

      {page === "guide" && (
        <section className="content form-panel">
          <small>HOW IT WORKS</small>
          <h2>Panduan GuildHub</h2>
          <ol>
            <li>Pilih turnamen yang tersedia.</li>
            <li>Baca format dan aturan pertandingan.</li>
            <li>Daftar menggunakan nickname dan UID.</li>
            <li>Ikuti jadwal dari penyelenggara.</li>
            <li>Kirim bukti hasil pertandingan sesuai instruksi panitia.</li>
          </ol>
          <p className="muted">
            Fitur upload bukti dan verifikasi panitia akan dibuat pada tahap berikutnya.
          </p>
        </section>
      )}

      <footer>GUILDHUB © 2026 • COMMUNITY TOURNAMENTS</footer>
    </div>
  );
                                                          }
