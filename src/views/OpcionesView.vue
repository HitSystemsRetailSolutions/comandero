<template>
  <div class="unified-layout">
    <div class="top-header">
      <div class="header-item" @click="volver">
        <MDBIcon icon="arrow-left" class="header-icon" />
        <span class="header-text">Volver</span>
      </div>
    </div>

    <div class="hero-header">
      <div class="hero-icon-wrap"><MDBIcon icon="sliders-h" class="hero-icon" /></div>
      <div class="hero-text">
        <h2 class="hero-title">Opciones</h2>
        <p class="hero-subtitle">Configura el comportamiento del comandero</p>
      </div>
    </div>

    <div class="preferencias-list">
      <div class="preferencia-item" :class="{ active: ocultarPrecios }" @click="ocultarPrecios = !ocultarPrecios">
        <div class="preferencia-info">
          <span class="preferencia-title">Ocultar precios de los suplementos</span>
          <span class="preferencia-description">Oculta el importe y la etiqueta «Gratis» al consultar los suplementos</span>
        </div>
        <label class="toggle-switch" @click.stop>
          <input type="checkbox" v-model="ocultarPrecios" />
          <span class="slider"></span>
        </label>
      </div>
    </div>

    <div class="actions-row">
      <button class="primary-btn" :disabled="loading" @click="guardar">
        <MDBIcon icon="check" class="me-2" />{{ loading ? "Guardando..." : "Guardar" }}
      </button>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import { MDBIcon } from "mdb-vue-ui-kit";
import { ref, onMounted } from "vue";
import router from "@/router";
import Swal from "sweetalert2";

export default {
  name: "OpcionesView",
  components: { MDBIcon },
  setup() {
    const ocultarPrecios = ref(false);
    const loading = ref(false);
    const parametrosActuales = ref({});

    const cargar = async () => {
      try {
        const { data } = await axios.post("parametros/getParametros");
        if (!data) throw new Error("No se han podido obtener los parámetros");
        parametrosActuales.value = data.params || {};
        ocultarPrecios.value = parametrosActuales.value.ocultarPreciosSuplementosComandero === "Si";
      } catch (error) {
        Swal.fire("Error", error.message || "No se ha podido cargar la configuración", "error");
      }
    };

    const guardar = async () => {
      if (loading.value) return;
      loading.value = true;
      try {
        const parametros = {
          ...parametrosActuales.value,
          ocultarPreciosSuplementosComandero: ocultarPrecios.value ? "Si" : "No",
        };
        const { data } = await axios.post("parametros/setPropiedad", { parametros, timeout: 30000 });
        if (!data) throw new Error("No se ha podido guardar la configuración");
        parametrosActuales.value = parametros;
        Swal.fire({ icon: "success", title: "Configuración guardada", timer: 1800, showConfirmButton: false });
      } catch (error) {
        Swal.fire("Error", error.message || "No se ha podido guardar la configuración", "error");
      } finally {
        loading.value = false;
      }
    };

    const volver = () => router.push("/configmenu");
    onMounted(cargar);

    return { ocultarPrecios, loading, guardar, volver };
  },
};
</script>

<style lang="scss" scoped>
.unified-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  padding: 15px;
  gap: 15px;
  background-color: #f8f9fa;
}

/* ── Top bar ── */
.top-header {
  display: flex;
  gap: 15px;
}

.header-item {
  background-color: #ffffff69;
  padding: 12px 18px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  cursor: pointer;
  transition: all 0.2s;
  border: 1px solid transparent;

  &:hover {
    transform: translateY(-2px);
    background-color: #ffffff80;
    border-color: #dee2e6;
  }
}

.header-icon {
  font-size: 1.1rem;
  color: #007bff;
}

.header-text {
  font-weight: 600;
  font-size: 1rem;
  color: #343a40;
}

/* ── Hero header: mismo patrón que Configuración Notas ── */
.hero-header {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px 22px;
  background-color: #ffffff69;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.hero-icon-wrap {
  width: 54px;
  height: 54px;
  border-radius: 14px;
  background: linear-gradient(135deg, #007bff22, #007bff44);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.hero-icon {
  font-size: 1.6rem;
  color: #007bff;
}

.hero-text {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.hero-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: #212529;
  margin: 0;
}

.hero-subtitle {
  font-size: 0.875rem;
  color: #6c757d;
  margin: 0;
}

/* ── Preferencias: tarjeta con el mismo aspecto que las filas de Notas ── */
.preferencias-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.preferencia-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 18px;
  border-radius: 12px;
  background-color: #ffffff69;
  border: 1px solid transparent;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.2s ease;
  cursor: pointer;

  &:hover {
    background-color: #ffffff90;
    border-color: #007bff44;
  }

  &.active {
    border-color: #007bff66;
    background-color: #ffffff;
  }
}

.preferencia-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
  min-width: 0;
}

.preferencia-title {
  font-weight: 700;
  color: #343a40;
  font-size: 0.95rem;
}

.preferencia-description {
  color: #6c757d;
  font-size: 0.875rem;
  line-height: 1.4;
}

/* Interruptor con el azul utilizado por la aplicación */
.toggle-switch {
  position: relative;
  width: 48px;
  height: 26px;
  flex: 0 0 48px;
  margin: 0;
}

.toggle-switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  inset: 0;
  cursor: pointer;
  background: #adb5bd;
  border-radius: 20px;
  transition: all 0.2s ease;
}

.slider::before {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  left: 3px;
  top: 3px;
  background: #fff;
  border-radius: 50%;
  transition: all 0.2s ease;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.toggle-switch input:checked + .slider {
  background: #007bff;
}

.toggle-switch input:checked + .slider::before {
  transform: translateX(22px);
}

/* ── Actions: mismos botones que Configuración Notas ── */
.actions-row {
  display: flex;
  gap: 12px;
  margin-top: auto;
  padding-top: 6px;
}

.primary-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: 12px;
  padding: 13px 16px;
  font-weight: 700;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.2s ease;
  background: #e6f7ef;
  color: #1a7a4a;
  border: 1.5px solid #b8e6d0;
  flex: 1;

  &:hover:not(:disabled) {
    background: #d4f0e2;
    border-color: #8fd4b4;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(26, 122, 74, 0.12);
  }

  &:disabled {
    opacity: 0.6;
    cursor: wait;
  }
}

@media (max-width: 640px) {
  .hero-header {
    padding: 16px;
  }

  .preferencia-item {
    padding: 14px;
  }
}
</style>