<script setup>
import { ref } from 'vue'

const experiencia = ref([
  {
    empresa: "Empresa Argentina de Navegación Aérea (EANA S.A)",
    puesto: "Analista administrativo",
    periodo: "2025",
    descripcion: "Administración de la Presidencia y Gerencia General. Además, influencia en la Gerencia de Sistemas al desarrollar una base de datos de todo el personal operativo del país. "
  },
    {
    empresa: "Voolkia Software & Services",
    puesto: "Analista funcional",
    periodo: "nov. 2023 - abr. 2024",
    descripcion: "Análisis, desarrollo e implementación de estrategias en el área de shipping de Mercado Libre. Enfocado en la mejora continua de la categorización de productos para la elaboración de una inteligencia artificial."
  },
  {
    empresa: "Raveraneme",
    puesto: "Data entry - Paralegal",
    periodo: "abr. 2022 - ago. 2023",
    descripcion: "Tareas administrativas en estudio jurídico apoderado de Swiss Medical ART, Provincia ART y Banco Galicia."
  }
])

const organizacion = ref([
  {
    rol: "Product Manager",
    organizacion: "EANA S.A",
    periodo: "2025",
    descripcion: "Actualmente lidero el proyecto de una base de datos con un gran impracto en la navegación aérea."
  }
])
</script>

<template>
  <section id="experiencia" class="section">
    <h2>Experiencia Laboral</h2>
    <div class="experiencia-list">
      <div v-for="exp in experiencia" :key="exp.empresa" class="experiencia-item">
        <h3>{{ exp.puesto }}</h3>
        <p class="empresa">{{ exp.empresa }}</p>
        <p class="periodo">{{ exp.periodo }}</p>
        <p class="descripcion">{{ exp.descripcion }}</p>
      </div>
    </div>
    <div class="experiencia-total">
      <p><strong>Experiencia Total:</strong> 3 años (2022-2025)</p>
    </div>
  </section>

  <section id="organizacion" class="section">
    <h2>Organización, Liderazgo y Actividades</h2>
    <div class="organizacion-list">
      <div v-for="org in organizacion" :key="org.rol" class="organizacion-item">
        <h3>{{ org.rol }}</h3>
        <p class="organizacion-nombre">{{ org.organizacion }}</p>
        <p class="periodo">{{ org.periodo }}</p>
        <p class="descripcion">{{ org.descripcion }}</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.section {
  margin-bottom: 3rem;
  padding: 2rem;
  background-color: #2d2d2d;
  border-radius: 8px;
  border: 1px solid #444;
}

.section h2 {
  color: #6654b4ff;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  border-bottom: 2px solid #555;
  padding-bottom: 0.5rem;
}

.section h3 {
  color: #6654b4ff;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.experiencia-list, .organizacion-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.experiencia-item, .organizacion-item {
  padding: 1.5rem;
  background-color: #3d3d3d;
  border-radius: 8px;
  border-left: 4px solid #666;
}

.empresa, .organizacion-nombre {
  color: #ffffff;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.periodo {
  color: #999;
  font-style: italic;
  margin-bottom: 1rem;
}

.descripcion {
  line-height: 1.6;
}

.experiencia-total {
  margin-top: 2rem;
  padding: 1rem;
  background-color: #3d3d3d;
  border-radius: 5px;
  text-align: center;
}

@media (max-width: 768px) {
  .section {
    padding: 1rem;
  }
}

@media (min-width: 769px) and (max-width: 1024px) {
  .section {
    padding: 1.5rem;
  }
  
  .section h2 {
    font-size: 1.8rem;
  }
  
  .section h3 {
    font-size: 1.15rem;
  }
}
</style>

