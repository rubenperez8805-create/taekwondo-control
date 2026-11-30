[Uploading index.html.html…]()
# taekwondo-control
es mi app para mis alumnos de taekwondo
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0B224B" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="TKD Control 360" />
  <title>Taekwondo Control 360° — Sistema Integral</title>

  <script>
    // Genera el Web App Manifest e ícono dinámicamente para permitir instalar como App en móvil/tablet
    (function() {
      const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" width="512" height="512" viewBox="0 0 512 512"><rect width="512" height="512" rx="110" fill="#0B224B"/><circle cx="256" cy="256" r="190" fill="#C8102E"/><text x="50%" y="54%" dominant-baseline="middle" text-anchor="middle" fill="#FFFFFF" font-family="Arial,sans-serif" font-weight="900" font-size="145">TKD</text></svg>`;
      const iconUrl = 'data:image/svg+xml;base64,' + btoa(iconSvg);
      const manifest = {
        name: 'Taekwondo Control 360°',
        short_name: 'TKD 360°',
        start_url: './',
        display: 'standalone',
        background_color: '#0B224B',
        theme_color: '#0B224B',
        icons: [
          { src: iconUrl, sizes: '192x192', type: 'image/svg+xml', purpose: 'any maskable' },
          { src: iconUrl, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
        ]
      };
      const blob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
      const link = document.createElement('link');
      link.rel = 'manifest';
      link.href = URL.createObjectURL(blob);
      document.head.appendChild(link);

      const appleIcon = document.createElement('link');
      appleIcon.rel = 'apple-touch-icon';
      appleIcon.href = iconUrl;
      document.head.appendChild(appleIcon);
    })();
  </script>

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    .ticket-sawtooth {
      background-image: radial-gradient(circle at 10px 0, transparent 7px, #ffffff 7.5px);
      background-size: 20px 12px;
      background-repeat: repeat-x;
    }
    @media print {
      body * { visibility: hidden; }
      #modalRecibo, #modalRecibo * { visibility: visible; }
      #modalRecibo { position: absolute; left: 0; top: 0; width: 100%; background: white; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="bg-[#0B224B] min-h-screen font-sans text-slate-800 pb-24">

  <!-- NOTIFICACIÓN FLOTANTE -->
  <div id="toastMsg" class="fixed bottom-5 right-5 z-50 hidden bg-green-600 text-white font-extrabold text-xs px-4 py-3 rounded-2xl shadow-2xl"></div>

  <!-- PANTALLA DE INICIO DE SESIÓN (SUPABASE AUTH) -->
  <div id="authGate" class="fixed inset-0 z-50 hidden bg-[#0B224B]/95 backdrop-blur flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4">
      <div class="text-center">
        <div class="inline-block bg-[#C8102E] text-white text-[10px] font-black px-3 py-1 rounded-full uppercase mb-2">Acceso Protegido</div>
        <h2 class="font-black text-xl text-[#0B224B]">Taekwondo Control 360°</h2>
        <p class="text-xs text-slate-500 mt-1">Inicia sesión con tu usuario de Supabase para sincronizar tus datos.</p>
      </div>

      <form onsubmit="iniciarSesionSupabase(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Correo electrónico</label>
          <input type="email" id="authEmail" required placeholder="admin@tu-dojang.com" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Contraseña</label>
          <input type="password" id="authPassword" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm" />
        </div>
        <div id="authError" class="hidden text-xs font-bold text-red-600 bg-red-50 border border-red-200 rounded-xl p-2.5"></div>
        <button type="submit" class="w-full bg-[#C8102E] hover:bg-red-700 text-white font-black py-3 rounded-2xl text-sm shadow">
          Entrar al sistema
        </button>
      </form>

      <button type="button" onclick="document.getElementById('authGate').classList.add('hidden')" class="w-full text-center text-xs font-bold text-slate-400 hover:text-slate-600 pt-1">
        Continuar sin iniciar sesión (solo lectura / local)
      </button>
    </div>
  </div>

  <!-- TOP BAR -->
  <header class="sticky top-0 z-30 bg-[#0B224B]/95 backdrop-blur border-b border-white/10 px-4 py-3">
    <div class="max-w-5xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 bg-white px-3.5 py-1.5 rounded-2xl shadow">
        <img id="headerLogo" src="" alt="Logo Dojang" class="w-8 h-8 rounded-full object-cover border border-[#0B224B]" />
        <div class="leading-tight">
          <div id="headerDojangNombre" class="font-black text-[#0B224B] text-xs sm:text-sm uppercase tracking-tight">DOJANG HALCONES</div>
          <div class="flex items-center gap-1.5">
            <span class="font-bold text-[#C8102E] text-[10px] tracking-wider">TAEKWONDO CONTROL 360°</span>
            <span id="badgeConexionNube" class="text-[9px] font-extrabold px-1.5 py-0.2 rounded bg-slate-200 text-slate-700">Local</span>
          </div>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-1.5">
        <select id="rolActivo" onchange="aplicarPermisosUI()" class="bg-white/10 text-white border border-white/20 rounded-xl px-2 py-1.5 text-xs font-bold focus:outline-none">
          <option value="ADMINISTRADOR" class="text-slate-900">Administrador</option>
          <option value="SABEOM O INSTRUCTOR" class="text-slate-900">Sabeom o Instructor</option>
          <option value="RECEPCIÓN" class="text-slate-900">Recepción</option>
          <option value="ASISTENTE" class="text-slate-900">Asistente</option>
          <option value="INVITADO" class="text-slate-900">Invitado</option>
        </select>

        <button type="button" onclick="cargarDesdeNube(true)" title="Sincronizar ahora con Supabase" class="bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold px-2.5 py-1.5 rounded-xl">
          ☁ Sincronizar
        </button>
        <button type="button" onclick="exportarRespaldo()" title="Descargar copia de seguridad" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-2.5 py-1.5 rounded-xl">
          ⬇ Respaldo
        </button>
        <label title="Cargar copia de seguridad" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-2.5 py-1.5 rounded-xl cursor-pointer">
          ⬆ Cargar
          <input type="file" accept=".json" onchange="importarRespaldo(this)" class="hidden" />
        </label>
        <button id="btnCerrarSesion" type="button" onclick="cerrarSesionSupabase()" title="Cerrar sesión" class="hidden bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-2.5 py-1.5 rounded-xl">
          Salir
        </button>
      </div>
    </div>

    <!-- NAVEGACIÓN PRINCIPAL -->
    <nav class="max-w-5xl mx-auto flex gap-1.5 overflow-x-auto pt-3 pb-1 text-xs font-extrabold">
      <button type="button" data-tab="inicio" onclick="switchTab('inicio')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-[#C8102E] text-white">Inicio</button>
      <button type="button" data-tab="alumnos" onclick="switchTab('alumnos')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">Alumnos</button>
      <button type="button" data-tab="alta" onclick="prepararNuevoAlumno(); switchTab('alta')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">+ Alta Alumno</button>
      <button type="button" data-tab="asistencia" onclick="switchTab('asistencia')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">Pasar Lista</button>
      <button type="button" data-tab="cobros" onclick="switchTab('cobros')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">Mensualidades y Caja</button>
      <button type="button" data-tab="examenes" onclick="switchTab('examenes')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">Cintas y Exámenes</button>
      <button type="button" data-tab="config" onclick="switchTab('config')" class="tab-btn px-3.5 py-2 rounded-xl whitespace-nowrap bg-white/10 text-blue-100 hover:bg-white/20">Dojang, Grupos y Equipo</button>
    </nav>
  </header>

  <main class="max-w-5xl mx-auto px-4 pt-6 space-y-6">

    <!-- ==================== 1. INICIO ==================== -->
    <section id="tab-inicio" class="tab-panel space-y-5">
      <div class="bg-white rounded-3xl p-5 shadow-xl">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4 mb-4">
          <div class="flex items-center gap-3">
            <div class="bg-red-50 border border-red-200 rounded-2xl px-3 py-1.5 text-center">
              <div id="dashDiaNum" class="font-black text-xl text-[#C8102E] leading-none">30</div>
              <div id="dashMesStr" class="font-bold text-[10px] text-red-700 uppercase">NOV</div>
            </div>
            <div>
              <div id="dashHora" class="text-xs font-bold text-slate-400">09:00 a. m.</div>
              <div id="dashSaludo" class="font-black text-lg text-[#0B224B]">¡Hola! Sabeom Jorge Ramírez</div>
            </div>
          </div>
          <button type="button" onclick="prepararNuevoAlumno(); switchTab('alta')" class="bg-[#C8102E] hover:bg-red-700 text-white font-extrabold text-xs px-4 py-2.5 rounded-xl shadow">
            + Inscribir alumno
          </button>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 mb-4 flex flex-wrap items-center justify-between gap-4">
          <div>
            <div class="text-[11px] font-extrabold text-slate-400 uppercase">Tu Dojang</div>
            <div class="flex items-baseline gap-2">
              <span id="statActivos" class="text-4xl font-black text-[#0B224B]">0</span>
              <span class="text-xs font-extrabold text-slate-500 uppercase">Alumnos activos</span>
            </div>
            <div id="statSaludAlerta" class="text-xs font-bold text-amber-700 mt-1">0 con alergias o padecimientos</div>
          </div>
          <div class="flex items-center gap-3">
            <div id="avatarsActivos" class="flex -space-x-2"></div>
            <button type="button" onclick="switchTab('alumnos')" class="bg-[#C8102E] text-white font-extrabold text-xs px-4 py-2.5 rounded-xl shadow">
              Ver alumnos &gt;
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 mb-5">
          <div class="bg-[#C8102E] text-white rounded-2xl p-4 shadow">
            <div class="text-xs font-bold opacity-90">● Grupos configurados</div>
            <div id="statGrupos" class="text-3xl font-black mt-1">0</div>
            <div class="text-xs opacity-90 mt-1">Horarios y categorías activas</div>
          </div>

          <div class="bg-[#0B224B] text-white rounded-2xl p-4 shadow">
            <div class="text-xs font-bold text-blue-200">● Caja / Cobrado</div>
            <div id="statCobradoMes" class="text-2xl font-black mt-1">$0</div>
            <div id="statMetaMes" class="text-xs text-blue-200 mt-1">de $0 mensuales</div>
          </div>

          <div class="bg-[#1E3A8A] text-white rounded-2xl p-4 shadow">
            <div class="text-xs font-bold text-blue-200">● Pagos vencidos / retardo</div>
            <div id="statVencidosCount" class="text-3xl font-black mt-1">0</div>
            <div id="statVencidosMonto" class="text-xs text-blue-200 mt-1">$0 por cobrar</div>
          </div>

          <div class="bg-[#1D4ED8] text-white rounded-2xl p-4 shadow">
            <div class="text-xs font-bold text-blue-100">● Listos para examen</div>
            <div id="statListosExamen" class="text-3xl font-black mt-1">0</div>
            <div class="text-xs text-blue-100 mt-1">3+ meses con su cinta actual</div>
          </div>
        </div>

        <div>
          <h3 class="text-xs font-extrabold text-slate-400 uppercase tracking-wider mb-2.5">Clases y Grupos del Dojang</h3>
          <div id="dashClasesLista" class="space-y-2.5"></div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. ALUMNOS ==================== -->
    <section id="tab-alumnos" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-3xl p-5 shadow-xl">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <span class="bg-[#C8102E] text-white font-extrabold text-[10px] px-2.5 py-1 rounded uppercase">Cinta Roja · Paso 5</span>
            <h2 class="text-xl font-black text-[#0B224B] mt-1">Alumnos, Mensualidades y Ficha Médica</h2>
          </div>
          <div class="flex flex-wrap gap-2">
            <input id="buscarAlumno" oninput="renderAlumnos()" type="text" placeholder="Buscar por nombre o grupo..." class="px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-semibold" />
            <select id="filtroEstadoPago" onchange="renderAlumnos()" class="px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold">
              <option value="todos">Todos los estados</option>
              <option value="al_corriente">Al corriente</option>
              <option value="por_vencer">Por vencer</option>
              <option value="vencido">Vencido</option>
            </select>
          </div>
        </div>

        <div id="gridAlumnos" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>
    </section>

    <!-- ==================== 3. ALTA / EDICIÓN DE ALUMNO ==================== -->
    <section id="tab-alta" class="tab-panel hidden space-y-5">
      <form id="formAlumno" onsubmit="guardarAlumno(event)" class="space-y-5">
        <input type="hidden" id="editAlumnoId" />

        <div class="flex items-center justify-between bg-white/10 text-white px-4 py-3 rounded-2xl">
          <div>
            <span class="bg-[#FACC15] text-[#0B224B] font-extrabold text-[10px] px-2.5 py-0.5 rounded uppercase">Cinta Amarilla · Paso 2</span>
            <h2 id="tituloFormAlumno" class="text-lg font-black mt-0.5">Inscribir Nuevo Alumno</h2>
          </div>
          <button type="button" onclick="prepararNuevoAlumno()" class="bg-white/15 hover:bg-white/25 text-white text-xs font-bold px-3 py-1.5 rounded-xl">
            Limpiar campos
          </button>
        </div>

        <section class="bg-white rounded-3xl p-6 shadow-xl">
          <div class="flex items-start gap-3 mb-4">
            <span class="w-8 h-8 rounded-full bg-slate-100 border flex items-center justify-center font-black text-[#0B224B]">1</span>
            <div>
              <h3 class="font-bold text-lg text-[#0B224B]">Datos del alumno</h3>
              <p class="text-xs text-slate-500">Nombre como va en su credencial y diploma, más su fotografía.</p>
            </div>
          </div>

          <div class="flex items-center gap-4 mb-4 p-3 bg-slate-50 rounded-2xl border border-dashed border-slate-300">
            <img id="previewFotoAlumno" src="" alt="Foto Alumno" class="w-16 h-16 rounded-full object-cover border-2 border-[#0B224B] bg-slate-200" />
            <div class="flex-1">
              <label class="block text-xs font-bold text-slate-700 mb-1">Fotografía del alumno (opcional, máx. 2 MB)</label>
              <input type="file" id="inputFotoAlumno" accept="image/*" onchange="comprimirYMostrarImagen(this, 'previewFotoAlumno', (b64) => fotoAlumnoBase64 = b64)" class="text-xs text-slate-600 file:mr-2 file:py-1.5 file:px-3 file:rounded-full file:border-0 file:text-xs file:font-bold file:bg-[#0B224B] file:text-white" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="sm:col-span-2">
              <label class="block text-xs font-bold text-slate-600 mb-1">Nombre completo *</label>
              <input type="text" id="alNombre" required placeholder="Ej. Andrés Rangel Soto" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Fecha de nacimiento</label>
              <input type="date" id="alNacimiento" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Teléfono del alumno (10 dígitos)</label>
              <input type="tel" id="alTelefono" maxlength="10" placeholder="Opcional · 10 dígitos" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Correo electrónico</label>
              <input type="email" id="alEmail" placeholder="Opcional" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">¿Cómo conoció el dojang?</label>
              <select id="alComoConocio" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200">
                <option value="">—</option>
                <option value="Redes Sociales">Redes Sociales</option>
                <option value="Recomendación">Recomendación</option>
                <option value="Pasó por el local">Pasó frente al dojang</option>
                <option value="Otro">Otro</option>
              </select>
            </div>
          </div>
        </section>

        <section class="bg-white rounded-3xl p-6 shadow-xl">
          <div class="flex items-start gap-3 mb-4">
            <span class="w-8 h-8 rounded-full bg-slate-100 border flex items-center justify-center font-black text-[#0B224B]">2</span>
            <div>
              <h3 class="font-bold text-lg text-[#0B224B]">Padre, madre o tutor</h3>
              <p class="text-xs text-slate-500">Si es menor de edad. A este WhatsApp llegan recordatorios de pago.</p>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Nombre del tutor</label>
              <input type="text" id="alTutorNombre" placeholder="Ej. Laura Soto" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Parentesco</label>
              <select id="alTutorParentesco" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200">
                <option value="Mamá">Mamá</option>
                <option value="Papá">Papá</option>
                <option value="Tutor/a">Tutor/a</option>
                <option value="Abuelo/a">Abuelo/a</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">WhatsApp del tutor</label>
              <input type="tel" id="alTutorWhatsapp" maxlength="10" placeholder="3312345678" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
          </div>
        </section>

        <section class="bg-white rounded-3xl p-6 shadow-xl">
          <div class="flex items-start gap-3 mb-4">
            <span class="w-8 h-8 rounded-full bg-slate-100 border flex items-center justify-center font-black text-[#0B224B]">3</span>
            <div>
              <h3 class="font-bold text-lg text-[#0B224B]">Clases y mensualidad</h3>
              <p class="text-xs text-slate-500">Grupo, cuota mensual, beca o cuota especial y cinta actual.</p>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Grupo / Categoría</label>
              <select id="alGrupoId" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200"></select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Cinta actual</label>
              <select id="alCintaId" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200"></select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Mensualidad / Cuota especial (MXN)</label>
              <input type="number" step="0.01" min="0" id="alCuotaEspecial" placeholder="Vacío = usa cuota del grupo (0 = becado)" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Fecha de inscripción</label>
              <input type="date" id="alFechaInscripcion" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
          </div>
        </section>

        <section class="bg-white rounded-3xl p-6 shadow-xl">
          <div class="flex items-start gap-3 mb-4">
            <span class="w-8 h-8 rounded-full bg-slate-100 border flex items-center justify-center font-black text-[#0B224B]">4</span>
            <div>
              <h3 class="font-bold text-lg text-[#0B224B]">Salud</h3>
              <p class="text-xs text-slate-500">Lo que el sabeom debe saber antes de entrenar.</p>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Alergias</label>
              <input type="text" id="alAlergias" placeholder="Ej. Penicilina" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Padecimientos</label>
              <input type="text" id="alPadecimientos" placeholder="Ej. asma, epilepsia, diabetes" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Lesiones o cuidados</label>
              <input type="text" id="alLesiones" placeholder="Ej. rodilla derecha operada" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Tipo de sangre</label>
              <select id="alSangre" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200">
                <option value="">—</option>
                <option>O+</option><option>O-</option><option>A+</option><option>A-</option>
                <option>B+</option><option>B-</option><option>AB+</option><option>AB-</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Seguro médico</label>
              <input type="text" id="alSeguro" placeholder="IMSS, NSS o póliza" class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-600 mb-1">Notas</label>
              <input type="text" id="alNotas" placeholder="Carácter, metas, torneos..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200" />
            </div>
          </div>
        </section>

        <button id="btnGuardarAlumno" type="submit" class="w-full bg-[#C8102E] hover:bg-red-700 text-white font-black py-4 rounded-2xl shadow-lg text-base tracking-wide">
          GUARDAR ALUMNO
        </button>
      </form>
    </section>

    <!-- ==================== 4. PASAR LISTA ==================== -->
    <section id="tab-asistencia" class="tab-panel hidden space-y-5">
      <div class="max-w-xl mx-auto bg-white rounded-3xl p-6 shadow-xl">
        <span class="bg-[#16A34A] text-white font-extrabold text-[10px] px-2.5 py-1 rounded uppercase">Cinta Verde · Paso 3</span>
        <h2 class="text-2xl font-black text-[#0B224B] mt-1">Pasas lista con un toque</h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 my-4">
          <div>
            <label class="block text-[11px] font-bold text-slate-500 uppercase mb-1">Grupo / Clase</label>
            <select id="asistGrupoSelect" onchange="renderPaseLista()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 font-bold text-sm"></select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text
