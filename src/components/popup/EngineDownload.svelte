<script lang="ts">
    // open: boolean
    let { edvar = $bindable() } = $props()
</script>

<div class="overlay" class:active={edvar.open}></div>
<dialog class="bottom" class:active={edvar.open}>
    <h1>Hi</h1>
</dialog>