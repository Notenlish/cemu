<script lang="ts">
  import Image from "astro/components/Image.astro";
  import PixelatedHeartIcon from "$assets/heart-pixelated-red.svg?url";  // use ?url so that it works with <img>
  import SimpleLink from "$lib/components/ui/SimpleLink/SimpleLink.svelte";
  import CoolLittleButton from "src/components/CoolLittleButton.svelte";

  let donationFaq: {
    type: "text" | "link" | "share" | "feedback";
    content: string;
    href?: string;
  }[][] = [
    [
      { type: "text", content: "Share this website with a friend. " },
      {
        type: "share",
        content: "Share",
      },
    ],
    [
      {
        type: "text",
        content: "Give feedback to this website. ",
      },
      { type: "feedback", content: "Feedback", href: "/feedback" },
    ],
  ];

  // below this needs to be clientside??
  import { onMount } from "svelte";
  import { gsap } from "gsap";

  onMount(() => {
    const elem = document.getElementById("help-tiled-bg");

    gsap.to(elem, {
      backgroundPosition: "96px 96px",
      ease: "linear",
      duration: 7,
      repeat: -1,
    });
  });
</script>

<section
  id="help"
  class="py-12 mb-12 sm:px-0 px-2 bg-red-100/70 relative z-0 overflow-clip"
>
  <!-- The fucking tiled bg -->
  <div
    id="help-tiled-bg"
    class="rotate-z-12 rotate-x-10 -translate-x-24 absolute bg-size-[96px] pixelated content-none bg-[url('/help-tiling-bg.png')] bg-repeat w-[300%] h-[300%] top-0 left-0 z-0 opacity-7"
  ></div>

  <!-- The fucking radial gradient -->
  <div
    class="bg-radial-[transparent,transparent] from-transparent to-[#FEEAEA] from-50% to-100% absolute w-full h-full left-0 top-0 content-none z-20"
  ></div>

  <div class="relative sm:container sm:mx-auto flex flex-col items-center z-50">
    <div class="flex items-center gap-2 mb-8">
      <img
        class="text-red-500 opacity-75"
        width={42}
        height={42}
        src={PixelatedHeartIcon}
        alt="heart"
      />
      <h2 class="text-2xl sm:text-3xl font-semibold text-red-700/70">
        Want to Help?
      </h2>
    </div>
    <p>You can help in the following ways:</p>
    <ul>
      {#each donationFaq as arr}
        <li class="list-disc mb-2">
          {#each arr as el}
            {#if el.type === "text"}
              <span>{el.content}</span>
            {:else if el.type === "link"}
              <SimpleLink href={el.href}>
                {el.content}
              </SimpleLink>
            {:else if el.type === "share"}
              <CoolLittleButton
                classStyle="-mb-2"
                variant="outline_pink"
                functionality="share"
                content={el.content}
              />
            {:else if el.type === "feedback"}
              <CoolLittleButton
                classStyle="-mb-2"
                variant="outline_pink"
                href="/feedback"
                openNewTab={true}
                content={el.content}
              />
            {/if}
          {/each}
        </li>
      {/each}
    </ul>
  </div>
</section>
