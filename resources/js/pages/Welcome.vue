<script setup lang="ts">
import AppLogoIcon from '@/components/AppLogoIcon.vue';
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs';
import { Head, Link, usePage } from '@inertiajs/vue3';
import { ArrowRight, Wallet } from 'lucide-vue-next';
import { computed } from 'vue';

interface App {
    key: string;
    name: string;
    description: string;
    category: 'finance';
    href: string;
}

const page = usePage();
const user = computed(() => page.props.auth.user);

const apps: App[] = [
    {
        key: 'financial-tracker',
        name: 'Financial Tracker',
        description: 'Track your income, expenses, and budgets — all in one place.',
        category: 'finance',
        href: route('login'),
    },
];

const financeApps = computed(() => apps.filter((app) => app.category === 'finance'));
</script>

<template>
    <Head title="Welcome" />

    <div class="flex min-h-screen flex-col bg-background text-foreground">
        <header class="border-b">
            <div class="mx-auto flex w-full max-w-5xl items-center justify-between px-6 py-4">
                <div class="flex items-center gap-2">
                    <AppLogoIcon class="size-7 fill-current text-foreground" />
                    <span class="text-sm font-semibold">Financial Tracker</span>
                </div>
                <nav class="flex items-center gap-2">
                    <Link v-if="user" :href="route('dashboard')">
                        <Button>Dashboard</Button>
                    </Link>
                    <template v-else>
                        <Link :href="route('login')">
                            <Button variant="ghost">Log in</Button>
                        </Link>
                        <Link :href="route('register')">
                            <Button>Register</Button>
                        </Link>
                    </template>
                </nav>
            </div>
        </header>

        <main class="mx-auto flex w-full max-w-5xl flex-1 flex-col items-center px-6 py-16">
            <div class="mb-10 max-w-xl text-center">
                <h1 class="text-3xl font-semibold tracking-tight">What do you want to work on?</h1>
                <p class="mt-2 text-muted-foreground">Choose a workspace to get started.</p>
            </div>

            <Tabs default-value="all" class="w-full">
                <div class="flex justify-center">
                    <TabsList>
                        <TabsTrigger value="all">All</TabsTrigger>
                        <TabsTrigger value="finance">Finance</TabsTrigger>
                    </TabsList>
                </div>

                <TabsContent value="all">
                    <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
                        <Link v-for="app in apps" :key="app.key" :href="app.href" class="block">
                            <Card class="h-full cursor-pointer transition hover:border-primary/50 hover:shadow-md">
                                <CardHeader>
                                    <div class="mb-2 flex size-10 items-center justify-center rounded-md bg-primary text-primary-foreground">
                                        <Wallet class="size-5" />
                                    </div>
                                    <CardTitle class="text-lg">{{ app.name }}</CardTitle>
                                    <CardDescription>{{ app.description }}</CardDescription>
                                </CardHeader>
                                <CardContent>
                                    <span class="inline-flex items-center gap-1 text-sm font-medium text-primary">
                                        Get started
                                        <ArrowRight class="size-4" />
                                    </span>
                                </CardContent>
                            </Card>
                        </Link>
                    </div>
                </TabsContent>

                <TabsContent value="finance">
                    <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
                        <Link v-for="app in financeApps" :key="app.key" :href="app.href" class="block">
                            <Card class="h-full cursor-pointer transition hover:border-primary/50 hover:shadow-md">
                                <CardHeader>
                                    <div class="mb-2 flex size-10 items-center justify-center rounded-md bg-primary text-primary-foreground">
                                        <Wallet class="size-5" />
                                    </div>
                                    <CardTitle class="text-lg">{{ app.name }}</CardTitle>
                                    <CardDescription>{{ app.description }}</CardDescription>
                                </CardHeader>
                                <CardContent>
                                    <span class="inline-flex items-center gap-1 text-sm font-medium text-primary">
                                        Get started
                                        <ArrowRight class="size-4" />
                                    </span>
                                </CardContent>
                            </Card>
                        </Link>
                    </div>
                </TabsContent>
            </Tabs>
        </main>
    </div>
</template>
