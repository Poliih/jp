<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const DATA_INICIO = new Date('2026-11-06T20:00:00')
const DATA_REENCONTRO = new Date('2026-12-20T23:30:00')
const DE = 'Poliana'
const PARA = 'Meu amorzinho'
const MENSAGEM = 'Entre 214.211.951 pessoas, você foi a minha escolha. E, se o mundo me desse infinitas chances de recomeçar, eu escolheria encontrar você em todas elas.'

const agora = ref(new Date())
let timer
onMounted(() => { timer = setInterval(() => (agora.value = new Date()), 1000) })
onUnmounted(() => clearInterval(timer))

const tempo = computed(() => {
  const ini = DATA_INICIO
  const fim = agora.value
  let anos = fim.getFullYear() - ini.getFullYear()
  let meses = fim.getMonth() - ini.getMonth()
  let dias = fim.getDate() - ini.getDate()
  let horas = fim.getHours() - ini.getHours()
  let minutos = fim.getMinutes() - ini.getMinutes()
  let segundos = fim.getSeconds() - ini.getSeconds()

  if (segundos < 0) { segundos += 60; minutos-- }
  if (minutos < 0) { minutos += 60; horas-- }
  if (horas < 0) { horas += 24; dias-- }
  if (dias < 0) { dias += new Date(fim.getFullYear(), fim.getMonth(), 0).getDate(); meses-- }
  if (meses < 0) { meses += 12; anos-- }

  return [
    { valor: anos, um: 'ano', varios: 'anos' },
    { valor: meses, um: 'mês', varios: 'meses' },
    { valor: dias, um: 'dia', varios: 'dias' },
    { valor: horas, um: 'hora', varios: 'horas' },
    { valor: minutos, um: 'minuto', varios: 'minutos' },
    { valor: segundos, um: 'segundo', varios: 'segundos' },
  ]
})

const totalDias = computed(() => {
  const inicio = new Date(
    DATA_INICIO.getFullYear(),
    DATA_INICIO.getMonth(),
    DATA_INICIO.getDate()
  )
  const hoje = new Date(
    agora.value.getFullYear(),
    agora.value.getMonth(),
    agora.value.getDate()
  )

  return Math.floor((hoje - inicio) / 86400000).toLocaleString('pt-BR')
})
const desde = DATA_INICIO.toLocaleDateString('pt-BR', {
  day: 'numeric', month: 'long', year: 'numeric',
})

const proximoMesversario = computed(() => {
  const hoje = agora.value

  const alvo = new Date(
    hoje.getFullYear(),
    hoje.getMonth(),
    DATA_INICIO.getDate(),
    DATA_INICIO.getHours(),
    DATA_INICIO.getMinutes()
  )

  if (alvo <= hoje) {
    alvo.setMonth(alvo.getMonth() + 1)
  }

  const faltam = Math.ceil(
    (alvo - hoje) / 86400000
  )

  return faltam === 1
    ? 'Amanhã é nosso mêsversário'
    : `Faltam ${faltam} dias pro próximo mêsversário`
})

const faltaParaVer = computed(() => {
  const diferenca = DATA_REENCONTRO - agora.value

  if (diferenca <= 0) {
    return null
  }

  const totalSegundos = Math.floor(diferenca / 1000)

  const dias = Math.floor(totalSegundos / 86400)
  const horas = Math.floor((totalSegundos % 86400) / 3600)
  const minutos = Math.floor((totalSegundos % 3600) / 60)
  const segundos = totalSegundos % 60

  return [
    { valor: dias, nome: 'dias' },
    { valor: horas, nome: 'horas' },
    { valor: minutos, nome: 'minutos' },
    { valor: segundos, nome: 'segundos' },
  ]
})

</script>

<template>
  <main class="ceu">
    <article class="carta">
      <div class="selo" aria-hidden="true">♥</div>

      <p class="para">Para {{ PARA }},</p>

      <h1 class="total">
        <span class="numero">{{ totalDias }}</span>
        <span class="legenda">dias juntos</span>
      </h1>

      <ul class="unidades">
        <li v-for="u in tempo" :key="u.um">
          <strong>{{ u.valor }}</strong>
          <span>{{ u.valor === 1 ? u.um : u.varios }}</span>
        </li>
      </ul>

      <p class="mensagem">{{ MENSAGEM }}</p>

      <div class="reencontro">
        <p class="reencontro-titulo">
          {{ faltaParaVer ? 'Até finalmente estarmos juntinhos...' : 'Nosso reencontro chegou! ❤️' }}
        </p>

        <div v-if="faltaParaVer" class="contagem">
          <div v-for="u in faltaParaVer" :key="u.nome">
            <strong>{{ String(u.valor).padStart(2, '0') }}</strong>
            <span>{{ u.nome }}</span>
          </div>
        </div>

        <p v-else class="reencontro-chegou">
          O tempo de espera acabou. Agora é hora de matar a saudade! ❤️
        </p>

        <!-- <p class="data-reencontro">20 de dezembro, às 23h30</p> -->
      </div>

      <footer class="rodape">
        <p>Desde {{ desde }}</p>
        <p>{{ proximoMesversario }}</p>
        <p class="assinatura">com amor, {{ DE }}</p>
      </footer>
    </article>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Caveat:wght@500;700&family=Young+Serif&display=swap');

:root {
  --ceu: #cfe0ee;
  --papel: #fdfaf4;
  --tinta: #1f3a7a;
  --selo: #c4243b;
  --suave: #5a6b8c;
}

* { box-sizing: border-box; margin: 0; }

body {
  font-family: 'Young Serif', Georgia, serif;
  background: var(--ceu);
  color: var(--tinta);
}

.ceu {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 2rem 1rem;
}

.carta {
  position: relative;
  width: min(100%, 40rem);
  background: var(--papel);
  padding: 3rem clamp(1.5rem, 5vw, 3.5rem);
  border: 10px solid transparent;
  border-image: repeating-linear-gradient(
    -45deg, var(--selo) 0 12px, var(--papel) 12px 20px, var(--tinta) 20px 32px, var(--papel) 32px 40px
  ) 10;
}

.selo {
  position: absolute;
  top: 1.25rem;
  right: 1.25rem;
  width: 3.5rem;
  height: 4rem;
  display: grid;
  place-items: center;
  font-size: 1.6rem;
  color: var(--papel);
  background: var(--selo);
  outline: 3px dotted var(--selo);
  outline-offset: 3px;
  transform: rotate(6deg);
}

.para, .assinatura {
  font-family: 'Caveat', cursive;
  font-size: 1.9rem;
}

.total {
  margin: 1.5rem 0 2rem;
  font-weight: 400;
  line-height: 1;
}

.numero {
  display: block;
  font-size: clamp(4.5rem, 18vw, 8rem);
  letter-spacing: -0.02em;
}

.legenda {
  font-family: 'Caveat', cursive;
  font-size: 2.2rem;
  color: var(--selo);
}

.unidades {
  list-style: none;
  padding: 1.25rem 0;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem 0.5rem;
  border-block: 1px dashed var(--suave);
}

.unidades li { display: flex; flex-direction: column; }
.unidades strong { font-size: 1.75rem; font-weight: 400; font-variant-numeric: tabular-nums; }
.unidades span { font-size: 0.9rem; color: var(--suave); }

.mensagem {
  margin: 2rem auto;
  font-size: 1.2rem;
  line-height: 1.8;
  max-width: 38ch;
  text-align: center;
}

.reencontro {
  margin: 2rem 0;
  padding: 1.5rem 1rem;
  text-align: center;
  background: #f7edf0;
  border: 1px dashed #c4243b;
}

.reencontro-titulo {
  font-family: 'Caveat', cursive;
  font-size: 1.8rem;
  color: var(--selo);
  margin-bottom: 1.25rem;
}

.contagem {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0.5rem;
}

.contagem div {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.contagem strong {
  font-size: clamp(1.5rem, 6vw, 2.5rem);
  font-weight: 400;
  font-variant-numeric: tabular-nums;
}

.contagem span {
  font-size: 0.75rem;
  color: var(--suave);
}

.data-reencontro {
  margin-top: 1.25rem;
  font-size: 0.85rem;
  color: var(--suave);
}

.reencontro-chegou {
  font-family: 'Caveat', cursive;
  font-size: 1.6rem;
}

.rodape p { color: var(--suave); line-height: 1.7; }
.rodape .assinatura { color: var(--tinta); margin-top: 0.75rem; }

@media (max-width: 420px) {
  .unidades { grid-template-columns: repeat(2, 1fr); }
  .selo { width: 2.8rem; height: 3.2rem; font-size: 1.2rem; }
}
</style>
