
Me da error por eso te lo pongo en md el C1 por eso lo tengo comentado en index si que llegue a poner bien el forward pero lo he tenido que borrar porque si no da error

@use "../abstracts" as *;

@layer components {
button {
    @include objetivo-tactil;

    &:hover {
      background-color: var(--color-acento-hover);
    }

    &:focus-visible {
      accent-color: var(--color-foco);
    }

    &:disabled {
      accent-color: var(--color-acento-tenue);
    }

    font-family: var(--fuente-base);
    font-size: var(--paso-0);
    accent-color: var(--color-acento);
    border: 1px solid var(--color-borde-control);
    border-radius: var(--radio-control);
    background-color: var(--color-superficie);
    color: var(--color-texto); 
  }

  .boton--secundario {
    border-color: currentcolor;
    background-color: transparent;
    color: var(--color-acento);

    &:hover {
      background-color: var(--color-acento-tenue);
    }
  }
}  