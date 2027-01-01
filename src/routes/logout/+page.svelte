<script lang="ts">
  /* eslint-disable @typescript-eslint/no-floating-promises */
  import { goto } from "$app/navigation";
  import { donationService } from "#lib/services/donation-service.js";

  donationService.clearSession();
  goto("/");
</script>
