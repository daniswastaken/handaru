<script setup lang="ts">
import BedrockPerfected from "../icons/BedrockPerfected.vue";
import Grafika from "../icons/Grafika.vue";
import InfiniteChemistry from "../icons/InfiniteChemistry.vue";
import Prefect from "../icons/Prefect.vue";
import Biomify from "../icons/Biomify.vue";
import CustomTitleTemplate from "../icons/CustomTitleTemplate.vue";
import BedrockTweaks from "../icons/BedrockTweaks.vue";
import Icona from "../icons/Icona.vue";
import Inperta from "../icons/Inperta.vue";
import Coda from "../icons/Coda.vue";
import Luminary from "../icons/Luminary.vue";
import Fateometer from "../icons/Fateometer.vue";
import Fairy from "../icons/Fairy.vue";
import Droplet from "../icons/Droplet.vue";
import WhyNotOSS from "../icons/WhyNotOSS.vue";
import Miaq from "../icons/Miaq.vue";
import Dailyearly from "../icons/Dailyearly.vue";

defineProps<{ projects: Record<string, any[]> }>();

function slug(name: string) {
    return name.toLowerCase().replace(/[\s\\/]+/g, "-");
}
</script>

<template>
    <div class="max-w-250 mx-auto">
        <p text-center mt--6 mb5 op50 text-lg>
            Creator, contributor, or maintainer.
        </p>
        <div class="pb5 mx-auto mt10 text-center">
            <div flex="~ gap-2 justify-center">
                <a
                    href="https://github.com/daniswastaken?tab=overview&from=2026-05-01&to=2026-05-02"
                    target="_blank"
                    class="group btn-blue"
                >
                    <div i-ph-github-logo group-hover="text-blue" />
                    GitHub
                </a>
                <a
                    href="https://www.curseforge.com/members/daniswastaken/projects"
                    target="_blank"
                    class="group btn-orange"
                >
                    <div i-simple-icons-curseforge group-hover="text-orange" />
                    CurseForge
                </a>
            </div>
            <hr class="w-50px mx-auto my-8 border-t border-0 border-hex-888 op30" />
        </div>
        <div v-for="key in Object.keys(projects)" :key="key" class="mb-10 last:mb-0">
            <div
                :id="slug(key)"
                select-none
                relative
                h18
                mt5
                mb-2
                pointer-events-none
            >
                <span
                    text-7em
                    color-transparent
                    absolute
                    left--6rem
                    top="1/2"
                    translate-y="-1/2"
                    font-black
                    leading-1em
                    text-stroke-1.5
                    text-stroke-hex-aaa
                    op20
                    dark:op20
                    uppercase
                    whitespace-nowrap
                    class="backgroundKey"
                    >{{ key }}</span
                >
                <!-- The normal text on top -->
                <span
                    absolute
                    text-3.5em
                    left--2rem
                    top="1/2"
                    translate-y="-1/2"
                    font-black
                    uppercase
                    whitespace-nowrap
                >
                    {{ key }}
                </span>
            </div>
            <div
                class="project-grid py-2 mx-auto w-fit justify-items-center md:justify-items-start"
                grid="~ cols-1 md:cols-2 lg:cols-3 gap-x-8 gap-y-4"
            >
                <a
                    v-for="(item, idx) in projects[key]"
                    :key="idx"
                    class="item relative flex items-center"
                    :href="item.link"
                    target="_blank"
                    :title="item.name"
                >
                    <div v-if="item.icon" class="pt-2 pr-5 flex-none">
                        <BedrockPerfected
                            v-if="item.icon === 'BedrockPerfected'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Grafika
                            v-else-if="item.icon === 'Grafika'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <InfiniteChemistry
                            v-else-if="item.icon === 'InfiniteChemistry'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Prefect
                            v-else-if="item.icon === 'Prefect'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Biomify
                            v-else-if="item.icon === 'Biomify'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <CustomTitleTemplate
                            v-else-if="item.icon === 'CustomTitleTemplate'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <BedrockTweaks
                            v-else-if="item.icon === 'BedrockTweaks'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Icona
                            v-else-if="item.icon === 'Icona'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Inperta
                            v-else-if="item.icon === 'Inperta'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Coda
                            v-else-if="item.icon === 'Coda'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Fairy
                            v-else-if="item.icon === 'Fairy'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Luminary
                            v-else-if="item.icon === 'Luminary'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Fateometer
                            v-else-if="item.icon === 'Fateometer'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Droplet
                            v-else-if="item.icon === 'Droplet'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <WhyNotOSS
                            v-else-if="item.icon === 'WhyNotOSS'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Miaq
                            v-else-if="item.icon === 'Miaq'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <Dailyearly
                            v-else-if="item.icon === 'Dailyearly'"
                            style="width: 2.25rem; height: 2.25rem;"
                            class="opacity-50"
                        />
                        <div
                            v-else
                            class="text-3xl opacity-50"
                            :class="item.icon || 'i-ph-cube-duotone'"
                        />
                    </div>
                    <div class="flex-auto">
                        <div class="text-normal">{{ item.name }}</div>
                        <div
                            class="desc text-sm font-normal transition-colors"
                            v-html="item.desc"
                        />
                    </div>
                </a>
            </div>
        </div>
    </div>
</template>

<style scoped>
.project-grid a.item {
    background: transparent;
    font-size: 1.1rem;
    width: 350px;
    max-width: 100%;
    padding: 0.5rem 0.875rem 0.875rem;
    border-radius: 3px;
    color: #8a8b8c;
    text-decoration: none;
    transition: background-color 0.3s ease, color 0.3s ease, opacity 0.3s ease;
}

.project-grid a.item .desc {
    color: #3d3e3f;
}

.project-grid a.item:hover {
    background: #88888811;
    color: inherit;
}

.project-grid a.item:hover .desc {
    color: #8a8b8c;
}

.project-grid a.item .opacity-50 {
    transition: opacity 0.3s ease;
}

.project-grid a.item:hover .opacity-50 {
    opacity: 0.9;
}

@media (max-width: 640px) {
    .item {
        width: 100%;
    }
}

@media (max-width: 768px) {
    /* Mobile Section Title Adjustments */
    .backgroundKey {
        left: -4.5rem !important;
    }
    
    .backgroundKey + span {
        left: 0rem !important;
    }
}
</style>
