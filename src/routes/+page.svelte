<script lang="ts">
  import { Image } from "@unpic/svelte";
</script>

<div class="flex flex-row min-h-screen justify-center items-center">
  <div class="">
    <h1
      class="relative font-redaction text-green text-9xl mt-[-10px] z-50 select-none"
    >
      Aiden
    </h1>
    <div class="">
      <div class="flex">
        <div class="flex text-center text-sm">
          <div class="flex gap-6">
            <div class="pt-10">
              <a href="/now">/now</a>
            </div>
            <div class="pt-20">
              <a href="/writing">/writing</a>
            </div>
            <div class="pt-4">
              <a href="/photos">/photos</a>
            </div>
            <div class="pt-14">
              <a href="/colophon">/colophon</a>
            </div>
          </div>
        </div>
        <Image
          src="/redmond.jpg"
          alt="profile"
          class="mt-[-60px] h-48 px-10 shrink-0"
        />
        <div class="relative z-20 flex flex-col gap-4 mt-[-20px]">
          <div class="flex flex-col">
            <p>my name is aiden</p>
            <p>i love making lots of things</p>
            <p>you might love them too</p>
          </div>

          <div class="flex gap-2">
            <a
              class="underline"
              href="https://www.are.na/aiden-redmond"
              target="_blank">@an</a
            >
            <a
              class="underline"
              href="https://substack.com/@aidenredmond"
              target="_blank">@ss</a
            >
            <a
              class="underline"
              href="https://www.last.fm/user/aidenredmond"
              target="_blank">@lf</a
            >
            <a
              class="underline"
              href="https://github.com/aredmondd"
              target="_blank">@gh</a
            >
          </div>
        </div>
      </div>
    </div>
    <h1
      class="relative mb-[-25px] mt-[-35px] ml-[260px] font-redaction text-green text-9xl z-30 select-none"
    >
      Redmond
    </h1>
  </div>
</div>
