<template lang="pug">
.curso-main-container.pb-3
  BannerInterno(:subTitulo="'3. Diseño de programas de medicina preventiva'")
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.overflow-hidden

    p.mb-0(data-aos="fade-up").mb-5 En el contexto actual, donde la salud laboral y la salud mental son prioritarias en las organizaciones, el análisis de resultados y la implementación de procesos de mejora continua se convierten en pilares para garantizar entornos de trabajo saludables, productivos y sostenibles. Para ello, es imprescindible contar con sistemas de medición robustos que integren:


    .row.justify-content-center.align-items-stretch.mb-4
      .col-lg-6.mb-4(data-aos="zoom-in-up")
        .custom-image-card-2.h-100
          img.custom-image-card__image(src="@/assets/curso/tema3/1.png" alt="")
          .custom-image-card__text.p-4
            h5.mb-2.text-center Indicadores cuantitativos
            p.mb-0 Tasas de absentismo, accidentes laborales, cumplimiento de exámenes médicos, rotación de personal o presenteísmo.
      .col-lg-6.mb-4(data-aos="zoom-in-down")
        .custom-image-card-2.h-100
          img.custom-image-card__image(src="@/assets/curso/tema3/2.png" alt="")
          .custom-image-card__text.p-4
            h5.mb-2.text-center Indicadores cualitativos
            p.mb-0 Percepción de clima laboral, niveles de estrés detectados en encuestas estandarizadas, entrevistas en profundidad, focus groups y testimonios del personal.




    .row.mb-5
      .col-lg-4
        figure
          img(src="@/assets/curso/tema3/3.png", data-aos="zoom-in")
      .col-lg-8
        p(data-aos="fade-left").mb-4 La retroalimentación a la dirección debe presentarse de manera clara y periódica (mensual, trimestral o semestral) mediante tableros de mando visuales, que permitan identificar tendencias, desviaciones frente a metas SMART y alertas tempranas. Estos insumos posibilitan a la alta dirección ajustar presupuestos, reasignar recursos y redefinir prioridades, asegurando que las iniciativas en salud mental y seguridad laboral tengan el respaldo estratégico necesario.
    
        .bg-color-1(style="background-color: #F9DAD6").p-4(data-aos="fade-left").mb-4
          .row.align-items-start
            .col-lg-auto
              img(src="@/assets/curso/tema3/4.svg", style="max-width: 90px").mx-auto
            .col-lg
              p.mb-0 Paralelamente, los programas preventivos existentes —desde sesiones de mindfulness y talleres de resiliencia hasta auditorías ergonómicas y simulacros de emergencia— deben adaptarse continuamente según los resultados del análisis. La adopción del ciclo PHVA (Planificar, Hacer, Verificar, Actuar) permite evaluar el impacto real de cada acción piloto —como reducción de días perdidos o incremento del compromiso laboral— antes de convertirla en una práctica estándar. Esta flexibilidad garantiza una respuesta ágil frente a cambios normativos, operativos o demográficos, evitando la obsolescencia de las intervenciones.
    
        
    .row.mb-5
      .col-lg-8
        .bg-color-1(style="background-color: #D3D2E6").px-4.py-5(data-aos="fade-left").mb-4
          p.mb-0 Finalmente, la comunicación constante con los trabajadores cierra el circuito de mejora continua. Compartir logros (por ejemplo, “20% menos de incidentes este trimestre”) fortalece el sentido de pertenencia, mientras que exponer los desafíos pendientes genera transparencia y confianza. La efectividad aumenta al utilizar múltiples canales —intranet, boletines, reuniones de equipo, carteleras físicas, plataformas móviles— y fomentar el feedback bidireccional mediante encuestas breves o buzones de sugerencias. Así, cada colaborador se convierte en un agente activo del cambio, y la organización avanza hacia una cultura resiliente, donde el bienestar de las personas y el logro de los objetivos de negocio se refuerzan mutuamente.
        
      .col-lg-4.d-none.d-sm-block
        figure
          img(src="@/assets/curso/tema3/5.png", data-aos="zoom-in").mb-4.mb-lg-0
    

    #t_3_1.titulo-segundo(data-aos="flip-up")
      h2 #[span 3.1] La importancia del análisis de resultados en salud laboral y mental
    
    p.mb-5 El análisis de resultados en salud laboral y mental permite transformar datos crudos en conocimientos accionables, impulsando mejoras sostenibles tanto en el bienestar de los empleados como en la eficacia organizacional.


    .bg-full-width.bg-fondo-slider.mb-0
      .p-4.p-md-5
        SlyderA(tipo="b").bg-white#slider-tema-3-1
          .row.align-items-center.p-4.p-md-5
            .col-lg-5.order-lg-2
              figure
                img(src="@/assets/curso/tema3/slide-1.png")
            .col-lg-7.order-lg-1
              h5 1. Recopilación de indicadores cuantitativos
              ul.lista-ul--color
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Tasas de ausentismo por enfermedad física y psicológica.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Rotación de personal y presenteísmo.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Frecuencia y gravedad de incidentes de seguridad.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Resultados de encuestas de clima laboral.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Niveles autoinformados de estrés y puntuaciones en escalas de burnout.
              p.mt-3 #[b Fuente:] sistemas de registro electrónico, plataformas de e-health, reportes de RR. HH.
          .row.align-items-center.p-4.p-md-5
            .col-lg-5.order-lg-2
              figure
                img(src="@/assets/curso/tema3/slide-2.png")
            .col-lg-7.order-lg-1
              h5 2. Complementación con indicadores cualitativos
              ul.lista-ul--color
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Entrevistas en profundidad con empleados clave.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 #[em Focus groups] por área o función.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Canales de #[em feedback] abierto (buzones físicos o digitales).
              p.mt-3 #[b Valor agregado:] permite interpretar el contexto de los datos numéricos, identificando causas como carga de trabajo, falta de reconocimiento o baja flexibilidad horaria.
          .row.align-items-center.p-4.p-md-5
            .col-lg-5.order-lg-2
              figure
                img(src="@/assets/curso/tema3/slide-3.png")
            .col-lg-7.order-lg-1
              h5 3. Análisis cruzado y detección de patrones
              ul.lista-ul--color
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Correlación entre picos de ausentismo y demandas estacionales.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Identificación de áreas con mayor incidencia de incidentes ergonómicos.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Relación entre niveles de #[em burnout] (DASS-21) y quejas por falta de recursos o liderazgo.
              p.mt-3 #[b Herramientas:] #[em Business Intelligence] y #[em dashboards] interactivos para visualizar tendencias, comparaciones y alertas tempranas de KPI.
          .row.align-items-center.p-4.p-md-5
            .col-lg-5.order-lg-2
              figure
                img(src="@/assets/curso/tema3/slide-4.png")
            .col-lg-7.order-lg-1
              h5 4. Contextualización y diseño de intervenciones
              ul.lista-ul--color
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Ajustes psicosociales y ergonómicos.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Redistribución de cargas de trabajo.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 Programas de mentoría y desarrollo de resiliencia.
          .row.align-items-center.p-4.p-md-5
            .col-lg-5.order-lg-2
              figure
                img(src="@/assets/curso/tema3/slide-5.png")
            .col-lg-7.order-lg-1
              h5 5. Toma de decisiones y mejora continua (PHVA)
              ul.lista-ul--color
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 #[b Planificar:] priorizar áreas de mayor impacto.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 #[b Hacer:] ejecutar proyectos piloto.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 #[b Verificar:] medir resultados con indicadores definidos.
                li.mb-0.d-flex
                  i.far.fa-arrow-alt-circle-right
                  p.mb-0 #[b Actuar:] estandarizar prácticas exitosas y ajustar las que requieran refinamiento.


    .bg-full-width.bg-color-2.mb-5
      .px-4.px-md-5.py-4
        .row.align-items-center
          .col-lg-auto
            img(src="@/assets/curso/tema3/6.svg", style="max-width: 90px").mx-auto
          .col-lg
            p.mb-0 Finalmente, la comunicación de resultados desde la alta dirección hasta los equipos operativos asegura la transparencia, fomenta el compromiso colectivo y convierte cada dato en una oportunidad para crear entornos laborales más seguros, saludables y productivos.
    
    
    #t_3_2.titulo-segundo(data-aos="flip-up")
      h2 #[span 3.2] Retroalimentación a la dirección: decisión basada en evidencia


    p.mb-5 Una vez analizados los resultados, es fundamental comunicar los hallazgos a la alta dirección de manera clara, visual y estratégica. La retroalimentación debe:

    .bg-full-width.bg-color(style="background-color: #FEE9C3;")
      .px-4.px-md-5.py-4
        .row.mb-0.align-items-center
          .col-lg-8
            ul.lista-ul--color
              li.mb-3.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Destacar logros y áreas de mejora, mostrando su impacto en la salud organizacional y el rendimiento global.yor impacto.
              li.mb-3.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Incluir análisis de riesgos y oportunidades, que faciliten la comprensión de la relevancia de invertir en programas de salud mental y laboral.
              li.mb-0.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Proponer recomendaciones concretas, factibles y alineadas con los objetivos estratégicos de la organización.

          .col-lg-4
            figure
              img(src="@/assets/curso/tema3/7.svg", alt="")


    .bg-color(style="background-color: #FCBA3D").mb-5
      .px-4.px-md-5.py-4
        p.mb-0 Este enfoque permite que las decisiones de la dirección sean fundamentadas en evidencia, fortaleciendo el compromiso con la mejora continua y asegurando que los recursos se destinen donde generen mayor impacto preventivo.

        

    #t_3_3.titulo-segundo(data-aos="flip-up")
      h2 #[span 3.3] Ajustes a programas y políticas existentes

    .row.mb-5
      .col-lg-4
        figure
          img(src="@/assets/curso/tema3/8.png", alt="")
      .col-lg-8
        p A partir de los resultados analizados y la retroalimentación recibida, la organización puede ajustar sus programas y políticas para que estos sean más efectivos, pertinentes y adaptativos. Entre las acciones más habituales se encuentran:

        .bg-color(style="background-color: #EAF5F4;").p-4
          ul.lista-ul--color
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Ampliación de recursos de apoyo psicológico y asesoría especializada.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Implementación de programas de gestión del estrés y talleres de resiliencia.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Revisión de cargas de trabajo y redistribución de tareas críticas.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Flexibilización de horarios y fomento del equilibrio vida-trabajo.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Promoción de hábitos y prácticas de bienestar en los equipos.

        .bg-color(style="background-color: #C4E3DF;").p-4
          p.mb-0 Estos cambios deben ser dinámicos y revisados periódicamente, permitiendo responder a necesidades emergentes, mantenerse alineados con normativas vigentes y garantizar impacto sostenido en la salud laboral.


    #t_3_4.titulo-segundo(data-aos="flip-up")
      h2 #[span 3.4] Comunicación de resultados a los trabajadores: transparencia y participación

    p.mb-4 La comunicación transparente y continua con los empleados es clave para fortalecer la cultura de bienestar y fomentar el sentido de pertenencia. Para ello:

    .bg-full-width.bg-color(style="background-color: #F9DAD6;").mb-5
      .px-4.px-md-5.py-4
        .row.mb-0.align-items-center
          .col-lg-8
            ul.lista-ul--color.mb-5
              li.mb-3.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Se deben informar los resultados de los análisis, las acciones implementadas y los próximos pasos.
              li.mb-3.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Es recomendable involucrar a los empleados en el proceso de mejora continua, solicitando feedback y promoviendo su participación activa.
              li.mb-0.d-flex
                i.far.fa-arrow-alt-circle-right
                p.mb-0 Se pueden emplear canales variados: reuniones presenciales o virtuales, boletines, intranet, plataformas móviles y espacios de diálogo.

            p Este enfoque genera confianza y compromiso colectivo, y transforma a cada colaborador en un agente activo del cambio hacia un entorno laboral saludable y sostenible.

          .col-lg-4
            figure
              img(src="@/assets/curso/tema3/9.svg", alt="")

    h2 La mejora continua como filosofía de gestión en salud laboral y mental

    p.mb-5 El ciclo de análisis, retroalimentación, ajuste y comunicación debe convertirse en una filosofía permanente de gestión, sustentada en el ciclo PHVA (Planificar, Hacer, Verificar, Actuar). Esta visión implica:


    .row.mb-5
      .col-lg-4
        figure
          img(src="@/assets/curso/tema3/10.png", alt="")
      .col-lg-8

        .bg-color(style="background-color: #E8E7F2;").p-4
          ul.lista-ul--color
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Optimización constante de programas y procesos.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Aprendizaje organizacional y adaptación frente a cambios internos o externos.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Liderazgo y compromiso de la alta dirección para impulsar recursos y políticas.
            li.mb-2.d-flex
              i.far.fa-arrow-alt-circle-right
              p.mb-0 Participación activa de todos los niveles organizacionales, favorecida por capacitación y sensibilización en salud mental y bienestar laboral.

        .bg-color(style="background-color: #BDBCD9;").p-4
          p.mb-0 Adoptar esta filosofía consolida una cultura organizacional resiliente, donde la salud de las personas y la sostenibilidad del negocio avanzan de manera conjunta.



    .bg-full-width.border-top.actividad.bg-color-actividad
      .p-4.p-md-5
        #Actividad                
          <Actividad :cuestionario="cuestionario"/>

    .bg-full-width.border-top.color-primario
      .p-4.p-md-5
        h2(data-aos="fade-left") MATERIAL COMPLEMENTARIO
        .row.material-complementario
          .col-12.col-md-6.col-lg-7
            p Los invitamos a explorar el material complementario de este curso, en esta sección encontrará recursos que le permitirán profundizar  y enriquecer su aprendizaje en los temas tratados en esta unidad.

            p.d-flex.my-4
              img.me-3(src='@/assets/componentes/link.svg' :style="{'max-width':'16px'}")
              a(href="https://www.papelesdelpsicologo.es/pdf/2773.pdf" target="_blank" rel="noopener noreferrer") Salanova, M., Llorens, S., & Martínez, I. M. (2016). Aportaciones desde la psicología organizacional positiva para desarrollar organizaciones saludables y resilientes. #[em Papeles del Psicólogo], 37(3), 177–184.

            p.d-flex.my-4
              img.me-3(src='@/assets/template/icono-yt.svg' :style="{'max-width':'16px'}")
              a(href="https://www.youtube.com/watch?v=LE5adj9UQpc" target="_blank" rel="noopener noreferrer") AENOR. (2023, 25 de octubre). Sesión ISO 45003 para la gestión del Riesgo psicosocial: complemento de ISO 45001 [Vídeo]. YouTube.  



          .col-12.col-md-6.col-lg-3.offset-lg-1
            figure
              img(src='@/assets/componentes/material-complementario.svg', alt='')

</template>

<script>
import Actividad from '@/components/actividad/Actividad.vue'
export default {
  name: 'Tema2',
  components: {
    Actividad,
  },
  data() {
    return {
      cuestionario: {
        tema: 'Herramientas colaborativas para la construcción de paz',
        titulo: 'Ponte a prueba',
        introduccion:
          'Demuestra lo que aprendiste en esta unidad y pon a prueba tus conocimientos.',
        barajarPreguntas: true,
        preguntas: [
          {
            id: 1,
            texto:
              '¿Qué significa el término "absentismo" en el entorno laboral?',
            imagen: '',
            barajarRespuestas: true,
            opciones: [
              {
                id: 'a',
                texto: 'La cantidad de horas extra trabajadas.',
                esCorrecta: false,
              },
              {
                id: 'b',
                texto: 'Proporción de tiempo de trabajo perdido por ausencias.',
                esCorrecta: true,
              },
              {
                id: 'c',
                texto: 'Nivel de satisfacción laboral.',
                esCorrecta: false,
              },
              {
                id: 'd',
                texto: 'Total satisfacción laboral.',
                esCorrecta: false,
              },
            ],
            mensaje_correcto: '¡Muy bien! Ha acertado la respuesta.',
            mensaje_incorrecto: 'Lo sentimos, su respuesta no es la correcta.',
          },
          {
            id: 2,
            texto:
              '¿Cuál es el principal objetivo del Balanced Scorecard en salud laboral?',
            imagen: '',
            barajarRespuestas: true,
            opciones: [
              {
                id: 'a',
                texto: 'Incrementar el absentismo.',
                esCorrecta: false,
              },
              {
                id: 'b',
                texto:
                  'Integrar indicadores financieros y no financieros para evaluar la estrategia.',
                esCorrecta: true,
              },
              {
                id: 'c',
                texto: 'Reducir el número de empleados.',
                esCorrecta: false,
              },
              {
                id: 'd',
                texto: 'Incrementar el número de empleados.',
                esCorrecta: false,
              },
            ],
            mensaje_correcto: '¡Muy bien! Ha acertado la respuesta.',
            mensaje_incorrecto: 'Lo sentimos, su respuesta no es la correcta.',
          },
          {
            id: 3,
            texto: '¿Qué describe mejor el clima laboral?',
            imagen: '',
            barajarRespuestas: true,
            opciones: [
              {
                id: 'a',
                texto: 'Temperatura del entorno de trabajo.',
                esCorrecta: false,
              },
              {
                id: 'b',
                texto:
                  'Percepción colectiva sobre el ambiente y condiciones laborales.',
                esCorrecta: true,
              },
              {
                id: 'c',
                texto: 'Nivel de ruido en el lugar de trabajo.',
                esCorrecta: false,
              },
              {
                id: 'd',
                texto: 'Imagen que los jefes tienen de la empresa.',
                esCorrecta: false,
              },
            ],
            mensaje_correcto: '¡Muy bien! Ha acertado la respuesta.',
            mensaje_incorrecto: 'Lo sentimos, su respuesta no es la correcta.',
          },
          {
            id: 4,
            texto: '¿Qué son los indicadores de desempeño?',
            imagen: '',
            barajarRespuestas: true,
            opciones: [
              {
                id: 'a',
                texto:
                  'Métricas para evaluar la efectividad de programas de salud laboral.',
                esCorrecta: true,
              },
              {
                id: 'b',
                texto: 'Herramientas para medir la temperatura.',
                esCorrecta: false,
              },
              {
                id: 'c',
                texto: 'Documentos legales de prevención.',
                esCorrecta: false,
              },
              {
                id: 'd',
                texto: 'Instrumentos laborales.',
                esCorrecta: false,
              },
            ],
            mensaje_correcto: '¡Muy bien! Ha acertado la respuesta.',
            mensaje_incorrecto: 'Lo sentimos, su respuesta no es la correcta.',
          },
          {
            id: 5,
            texto: '¿Qué mide la satisfacción laboral?',
            imagen: '',
            barajarRespuestas: true,
            opciones: [
              {
                id: 'a',
                texto: 'Grado de motivación y conformidad de los empleados.',
                esCorrecta: true,
              },
              {
                id: 'b',
                texto: 'Nivel de absentismo.',
                esCorrecta: false,
              },
              {
                id: 'c',
                texto: 'Cumplimiento legal de la empresa.',
                esCorrecta: false,
              },
              {
                id: 'd',
                texto: 'La cantidad de empleados.',
                esCorrecta: false,
              },
            ],
            mensaje_correcto: '¡Muy bien! Ha acertado la respuesta.',
            mensaje_incorrecto: 'Lo sentimos, su respuesta no es la correcta.',
          },
        ],
        mensaje_final_aprobado:
          '¡Felicidades! Has superado la prueba con éxito.',
        mensaje_final_reprobado:
          'Te recomendamos repasar nuevamente la unidad para reforzar los conceptos clave antes de volver a intentarlo.',
      },
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
}
</script>

<style lang="sass">
.bg-color-actividad
  background-color: #EBF1F5
</style>
