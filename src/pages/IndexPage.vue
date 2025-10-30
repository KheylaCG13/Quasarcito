<template>
  <q-layout view="lHh Lpr lFf" class="bg-white text-dark">
    <q-page-container>
      <q-page class="flex flex-center q-pa-xl">
        <div
          class="q-pa-xl q-mx-auto text-center bg-white shadow-2 rounded-borders"
          style="max-width: 600px; border: 2px solid #8e44ad;"
        >
          <!-- FOTO OPCIONAL -->
          <div class="q-mb-md">
            <q-avatar size="120px" class="q-mb-sm">
              <!-- Reemplaza el src con tu foto -->
              <img
                src="public/images/Mangolete Sexy.jpg"
              />
            </q-avatar>
          </div>

          <!-- NOMBRE -->
          <div class="text-h5 text-bold text-purple q-mb-xs">
            Kheyla Sanheli Condor Garcia
          </div>

          <!-- ROL -->
          <div class="text-subtitle1 text-grey-8 q-mb-md">
            Estudiante de Ingeniería de Tecnología de Información y Sistemas  
            <br />Universidad ESAN
          </div>

          <!-- DESCRIPCIÓN -->
          <p class="text-body1 text-grey-9 q-mb-lg">
            Soy una apasionada por la tecnología y la innovación, con interés en
            el desarrollo de soluciones digitales que generen impacto real.  
            Me motiva aprender, colaborar y aportar ideas que transformen
            procesos mediante el uso inteligente de la información.
          </p>

          <!-- HABILIDADES -->
          <div class="q-mb-lg">
            <div class="text-subtitle2 text-purple text-bold q-mb-sm">
              Habilidades principales
            </div>
            <div class="row justify-center q-gutter-sm">
              <q-chip color="purple-2" text-color="purple" icon="code">
                Desarrollo Web (Vue / Quasar)
              </q-chip>
              <q-chip color="purple-2" text-color="purple" icon="memory">
                Programación en C++ / Python
              </q-chip>
              <q-chip color="purple-2" text-color="purple" icon="psychology">
                Análisis de Datos
              </q-chip>
              <q-chip color="purple-2" text-color="purple" icon="group_work">
                Trabajo en equipo
              </q-chip>
              <q-chip color="purple-2" text-color="purple" icon="emoji_objects">
                Creatividad e innovación
              </q-chip>
            </div>
          </div>

          <!-- CONTACTO -->
          <div class="q-mb-lg">
            <div class="text-subtitle2 text-purple text-bold q-mb-sm">
              Contacto
            </div>
            <div class="column items-center q-gutter-xs text-grey-8">
              <div>
                <q-icon name="email" size="18px" class="q-mr-xs" />
                kheylacg123@gmail.com
              </div>
              <div>
                <q-icon name="phone" size="18px" class="q-mr-xs" />
                +51 950 445 334
              </div>
              <div>
                <q-icon name="place" size="18px" class="q-mr-xs" />
                Lima, Perú
              </div>
            </div>
          </div>

          <!-- REDES SOCIALES -->
          <div>
            <div class="text-subtitle2 text-purple text-bold q-mb-sm">
              Redes sociales
            </div>
            <div class="row justify-center q-gutter-md">
              <q-btn
              round
              color="purple"
              type="a"
              href="https://github.com/KheylaCG13"
              target="_blank"
            >
              <img src="/icons/github.png" style="width: 24px; height: 24px;" />
            </q-btn>

              <q-btn
                round
                color="purple"
                type="a"
                href="https://www.linkedin.com/in/kheyla-condor-741226298/"
                target="_blank"
              >
                <img src="icons/social.png" style="width: 24px; height: 24px;" />
              </q-btn>
              <q-btn
                round
                color="purple"
                type="a"
                href="https://www.instagram.com/kheylac137/"
                target="_blank"
              >
                 <img src="/icons/instagram.png" style="width: 24px; height: 24px;" />
              </q-btn>
            </div>
          </div>
        </div>
      </q-page>
    </q-page-container>
  </q-layout>
</template>
