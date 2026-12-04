<template>
  <Html lang="en">
    <Head>
      <Link rel="icon" href="/favicon.ico" type="image/x-icon" />
    </Head>

    <Body>
      <AppHeader />

      <main class="main">
        <slot />
      </main>

      <AppFooter />
    </Body>
  </Html>
</template>
