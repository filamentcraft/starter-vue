<script setup lang="ts">
import { Form, Head, Link, router, usePage } from '@inertiajs/vue3';
import {
    Check,
    CircleAlert,
    Eye,
    ExternalLink,
    Globe,
    House,
    Inbox,
    Palette,
    PanelsTopLeft,
    PencilRuler,
    Undo2,
} from '@lucide/vue';
import { computed, ref } from 'vue';
import Heading from '@/components/Heading.vue';
import InputError from '@/components/InputError.vue';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinner';
import WebsiteLookMeta from '@/components/WebsiteLookMeta.vue';
import WebsiteLookPreview from '@/components/WebsiteLookPreview.vue';
import { cn } from '@/lib/utils';
import { inbox, look, show, status, store } from '@/routes/website';
import { undo } from '@/routes/website/look';
import type { Team, Website, WebsiteLook } from '@/types';

type Props = {
    website: Website | null;
    looks: WebsiteLook[];
    defaultLook: string;
};

const props = defineProps<Props>();

defineOptions({
    layout: (props: { currentTeam?: Team | null }) => ({
        breadcrumbs: [
            {
                title: 'Website',
                href: props.currentTeam ? show(props.currentTeam.slug) : '/',
            },
        ],
    }),
});

const page = usePage();

const teamSlug = computed(() => page.props.currentTeam?.slug ?? '');

const selectedLook = ref(props.defaultLook);
const updating = ref(false);
const pendingLook = ref<string | null>(null);

const setLive = (live: boolean) => {
    router.visit(status(teamSlug.value), {
        data: { live },
        preserveScroll: true,
        onStart: () => (updating.value = true),
        onFinish: () => (updating.value = false),
    });
};

const applyLook = (value: string) => {
    router.visit(look(teamSlug.value), {
        data: { look: value },
        preserveScroll: true,
        onStart: () => (pendingLook.value = value),
        onFinish: () => (pendingLook.value = null),
    });
};

const undoLook = () => {
    router.visit(undo(teamSlug.value), {
        preserveScroll: true,
        onStart: () => (pendingLook.value = 'undo'),
        onFinish: () => (pendingLook.value = null),
    });
};
</script>

<template>
    <Head title="Website" />

    <div class="mx-auto flex w-full max-w-6xl flex-col gap-10 p-4 md:p-6">
        <template v-if="website">
            <header
                class="flex flex-col gap-4 sm:flex-row sm:items-start sm:justify-between"
            >
                <div class="flex min-w-0 flex-col gap-2">
                    <div class="flex flex-wrap items-center gap-2">
                        <h1 class="text-xl font-semibold tracking-tight">
                            {{ website.name }}
                        </h1>
                        <Badge
                            :variant="website.isLive ? 'default' : 'secondary'"
                            class="gap-1.5"
                        >
                            <span
                                :class="
                                    cn(
                                        'size-1.5 rounded-full',
                                        website.isLive
                                            ? 'bg-emerald-400'
                                            : 'bg-muted-foreground',
                                    )
                                "
                                aria-hidden="true"
                            />
                            {{ website.statusLabel }}
                        </Badge>
                    </div>
                    <a
                        v-if="website.isLive"
                        :href="website.url"
                        target="_blank"
                        rel="noreferrer"
                        class="inline-flex max-w-full items-center gap-1 text-sm break-all text-muted-foreground underline-offset-4 hover:underline"
                    >
                        {{ website.url }}
                        <ExternalLink class="size-3.5 shrink-0" />
                    </a>
                    <p v-else class="text-sm text-muted-foreground">
                        Visitors can't see this website until you put it online.
                    </p>
                </div>

                <div class="flex flex-wrap gap-2">
                    <Button
                        variant="outline"
                        :disabled="updating"
                        @click="setLive(!website.isLive)"
                    >
                        <Spinner v-if="updating" />
                        {{ website.isLive ? 'Take offline' : 'Put online' }}
                    </Button>
                    <Button v-if="website.editUrl" as-child>
                        <a :href="website.editUrl">
                            <PencilRuler />
                            Open editor
                        </a>
                    </Button>
                </div>
            </header>

            <div
                v-if="website.pendingChanges > 0"
                role="status"
                class="flex items-start gap-3 rounded-xl border border-amber-300/60 bg-amber-50 p-4 text-sm text-amber-950 dark:border-amber-400/30 dark:bg-amber-400/10 dark:text-amber-100"
            >
                <CircleAlert class="mt-0.5 size-4 shrink-0" />
                <p>
                    {{
                        website.pendingChanges === 1
                            ? 'One page has saved changes that visitors don’t see yet.'
                            : `${website.pendingChanges} pages have saved changes that visitors don’t see yet.`
                    }}
                    Open the page in the editor and click
                    <strong>Publish</strong>.
                </p>
            </div>

            <div class="grid gap-8 lg:grid-cols-[minmax(0,1fr)_320px]">
                <section class="flex flex-col gap-3">
                    <Heading
                        variant="small"
                        title="Pages"
                        description="Add, rename or delete pages from the page menu in the editor."
                    />

                    <ul class="divide-y rounded-xl border">
                        <li
                            v-for="websitePage in website.pages"
                            :key="websitePage.id"
                            class="flex flex-col gap-3 p-4 sm:flex-row sm:items-center sm:justify-between"
                        >
                            <div class="flex min-w-0 flex-col gap-1">
                                <div class="flex flex-wrap items-center gap-2">
                                    <House
                                        v-if="websitePage.isHomepage"
                                        class="size-4 text-muted-foreground"
                                        aria-label="Homepage"
                                    />
                                    <span class="truncate font-medium">
                                        {{ websitePage.name }}
                                    </span>
                                    <Badge
                                        v-if="!websitePage.isPublished"
                                        variant="outline"
                                    >
                                        Draft
                                    </Badge>
                                    <Badge
                                        v-if="websitePage.hasUnpublishedChanges"
                                        variant="outline"
                                        class="border-amber-300 text-amber-800 dark:border-amber-400/40 dark:text-amber-200"
                                    >
                                        Unpublished changes
                                    </Badge>
                                </div>
                                <span class="text-sm text-muted-foreground">
                                    {{ websitePage.path
                                    }}{{
                                        websitePage.updatedAt
                                            ? ` · edited ${websitePage.updatedAt}`
                                            : ''
                                    }}
                                </span>
                            </div>

                            <div class="flex shrink-0 gap-2">
                                <Button
                                    v-if="websitePage.url"
                                    variant="ghost"
                                    size="sm"
                                    as-child
                                >
                                    <a
                                        :href="websitePage.url"
                                        target="_blank"
                                        rel="noreferrer"
                                        :aria-label="`View ${websitePage.name}`"
                                    >
                                        <ExternalLink />
                                        View
                                    </a>
                                </Button>
                                <Button variant="outline" size="sm" as-child>
                                    <a
                                        :href="websitePage.editUrl"
                                        :aria-label="`Edit ${websitePage.name}`"
                                    >
                                        <PencilRuler />
                                        Edit
                                    </a>
                                </Button>
                            </div>
                        </li>
                    </ul>
                </section>

                <aside class="flex flex-col gap-4">
                    <div class="flex flex-col gap-3 rounded-xl border p-4">
                        <div class="flex items-center gap-2">
                            <Inbox class="size-4 text-muted-foreground" />
                            <h2 class="font-medium">Inbox</h2>
                            <Badge v-if="website.unreadSubmissions > 0">
                                {{ website.unreadSubmissions }} new
                            </Badge>
                        </div>

                        <p
                            v-if="website.latestSubmissions.length === 0"
                            class="text-sm text-muted-foreground"
                        >
                            Messages from your contact form show up here.
                        </p>
                        <ul v-else class="flex flex-col gap-3">
                            <li
                                v-for="submission in website.latestSubmissions"
                                :key="submission.id"
                                class="flex flex-col gap-0.5 text-sm"
                            >
                                <span class="flex items-center gap-2">
                                    <span
                                        v-if="!submission.isRead"
                                        class="size-1.5 shrink-0 rounded-full bg-primary"
                                        aria-label="Unread"
                                    />
                                    <span class="truncate font-medium">
                                        {{
                                            submission.sender ||
                                            submission.typeLabel
                                        }}
                                    </span>
                                    <span
                                        class="ml-auto shrink-0 text-xs text-muted-foreground"
                                    >
                                        {{ submission.receivedAt }}
                                    </span>
                                </span>
                                <span
                                    v-if="submission.excerpt"
                                    class="line-clamp-2 text-muted-foreground"
                                >
                                    {{ submission.excerpt }}
                                </span>
                            </li>
                        </ul>

                        <div>
                            <Button variant="outline" size="sm" as-child>
                                <Link :href="inbox(teamSlug)">Open inbox</Link>
                            </Button>
                        </div>
                    </div>

                    <div class="flex flex-col gap-3 rounded-xl border p-4">
                        <div class="flex items-center gap-2">
                            <PanelsTopLeft
                                class="size-4 text-muted-foreground"
                            />
                            <h2 class="font-medium">Shared areas</h2>
                        </div>
                        <p class="text-sm text-muted-foreground">
                            Shown on every page: navigation, logo and footer
                            links.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <template
                                v-for="region in website.regions"
                                :key="region.name"
                            >
                                <Button
                                    v-if="region.editUrl"
                                    variant="outline"
                                    size="sm"
                                    as-child
                                >
                                    <a :href="region.editUrl">{{
                                        region.name
                                    }}</a>
                                </Button>
                            </template>
                        </div>
                    </div>
                </aside>
            </div>

            <section class="flex flex-col gap-4">
                <div
                    class="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between"
                >
                    <Heading
                        variant="small"
                        title="Look"
                        description="Colors, fonts and button shapes. Switching keeps your pages and words."
                    />
                    <div class="flex flex-wrap gap-2">
                        <Button
                            v-if="website.canUndoLook"
                            variant="outline"
                            size="sm"
                            :disabled="pendingLook !== null"
                            @click="undoLook"
                        >
                            <Spinner v-if="pendingLook === 'undo'" />
                            <Undo2 v-else />
                            {{
                                website.undoLookLabel
                                    ? `Undo switch to ${website.undoLookLabel}`
                                    : 'Undo last change'
                            }}
                        </Button>
                        <Button
                            v-if="website.themesUrl"
                            variant="ghost"
                            size="sm"
                            as-child
                        >
                            <a :href="website.themesUrl">
                                <Palette />
                                Browse themes in the editor
                            </a>
                        </Button>
                    </div>
                </div>

                <ul class="grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
                    <li
                        v-for="option in looks"
                        :key="option.value"
                        :class="
                            cn(
                                'flex flex-col gap-3 rounded-xl border p-3',
                                website.look === option.value &&
                                    'border-primary ring-1 ring-primary',
                            )
                        "
                    >
                        <WebsiteLookPreview :look="option" />
                        <div class="flex items-center justify-between gap-2">
                            <span class="font-medium">{{ option.label }}</span>
                            <Badge
                                v-if="website.look === option.value"
                                variant="secondary"
                            >
                                <Check />
                                Current
                            </Badge>
                        </div>
                        <p class="text-sm text-muted-foreground">
                            {{ option.description }}
                        </p>
                        <WebsiteLookMeta :look="option" />
                        <div class="mt-auto flex flex-col gap-1">
                            <Button
                                v-if="website.look !== option.value"
                                variant="outline"
                                size="sm"
                                :disabled="pendingLook !== null"
                                @click="applyLook(option.value)"
                            >
                                <Spinner v-if="pendingLook === option.value" />
                                Use this look
                            </Button>
                            <Button
                                v-if="website.lookPreviewUrls[option.value]"
                                variant="ghost"
                                size="sm"
                                class="text-muted-foreground"
                                as-child
                            >
                                <a
                                    :href="
                                        website.lookPreviewUrls[option.value] ??
                                        undefined
                                    "
                                    :aria-label="`Preview with its pages: ${option.label}`"
                                >
                                    <Eye />
                                    Preview with its pages
                                </a>
                            </Button>
                        </div>
                    </li>
                </ul>

                <p class="text-sm text-muted-foreground">
                    <strong class="font-medium text-foreground"
                        >Use this look</strong
                    >
                    restyles the pages you have and keeps every word.
                    <strong class="font-medium text-foreground"
                        >Preview with its pages</strong
                    >
                    opens the editor on the full theme, sample pages included,
                    and changes nothing until you apply it there.
                </p>

                <p
                    v-if="website.look === null"
                    class="text-sm text-muted-foreground"
                >
                    Your website has its own customized look. Picking one here
                    replaces those colors and fonts, and you can undo it.
                </p>
            </section>
        </template>

        <section v-else class="flex flex-col gap-6">
            <Heading
                title="Create your website"
                :description="`Pick a look for ${page.props.currentTeam?.name ?? 'your team'}. You get a Home, Services, About and Contact page, ready to edit. Colors, fonts and every word can change later.`"
            />

            <Form
                v-bind="store.form(teamSlug)"
                class="flex flex-col gap-6"
                v-slot="{ errors, processing }"
            >
                <input type="hidden" name="look" :value="selectedLook" />

                <div
                    role="radiogroup"
                    aria-label="Website look"
                    class="grid gap-4 sm:grid-cols-2 xl:grid-cols-4"
                >
                    <button
                        v-for="option in looks"
                        :key="option.value"
                        type="button"
                        role="radio"
                        :aria-checked="selectedLook === option.value"
                        :class="
                            cn(
                                'flex cursor-pointer flex-col gap-3 rounded-xl border p-3 text-left transition-colors',
                                'hover:bg-accent/50 focus-visible:ring-2 focus-visible:ring-ring focus-visible:outline-none',
                                selectedLook === option.value &&
                                    'border-primary bg-accent/40 ring-1 ring-primary',
                            )
                        "
                        @click="selectedLook = option.value"
                    >
                        <WebsiteLookPreview :look="option" />
                        <span class="flex items-center justify-between gap-2">
                            <span class="font-medium">{{ option.label }}</span>
                            <Check
                                v-if="selectedLook === option.value"
                                class="size-4 text-primary"
                            />
                        </span>
                        <span class="text-sm text-muted-foreground">
                            {{ option.description }}
                        </span>
                        <WebsiteLookMeta :look="option" />
                    </button>
                </div>

                <InputError :message="errors.look" />

                <div>
                    <Button
                        type="submit"
                        :disabled="processing || selectedLook === ''"
                    >
                        <Spinner v-if="processing" />
                        <Globe v-else />
                        Create website
                    </Button>
                </div>
            </Form>
        </section>
    </div>
</template>
