<script setup lang="ts">
import { Form, Head, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';
import SecurityController from '@/actions/App/Http/Controllers/Settings/SecurityController';
import DeleteUser from '@/components/DeleteUser.vue';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import { Button } from '@/components/ui/button';
import { Label } from '@/components/ui/label';
import { edit } from '@/routes/security';

type Props = {
    passwordRules?: string;
};

const props = defineProps<Props>();
const page = usePage();
const hasPassword = computed<boolean>(() => Boolean((page.props.auth as { hasPassword?: boolean } | undefined)?.hasPassword ?? true));

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Keamanan & Kata Sandi',
                href: edit(),
            },
        ],
    },
});
</script>

<template>
    <div class="space-y-4 sm:space-y-6">
        <Head title="Keamanan & Kata Sandi - SatuKirim" />

        <div class="rounded-xl bg-white border border-stone-200/80 p-4 sm:p-5 shadow-2xs">
            <Form
                v-bind="SecurityController.update.form()"
                :options="{
                    preserveScroll: true,
                }"
                reset-on-success
                :reset-on-error="[
                    'password',
                    'password_confirmation',
                    'current_password',
                ]"
                class="space-y-4"
                v-slot="{ errors, processing }"
            >
                <p
                    v-if="!hasPassword"
                    class="rounded-lg border border-[#853953]/20 bg-[#fdf2f6] px-3.5 py-2.5 text-xs text-[#612D53] leading-relaxed"
                >
                    Akun Anda terdaftar melalui Google dan belum memiliki kata sandi. Buat kata sandi di bawah ini agar Anda juga bisa masuk menggunakan email dan kata sandi.
                </p>

                <div v-if="hasPassword" class="grid gap-1.5">
                    <Label for="current_password" class="text-xs sm:text-sm font-semibold text-stone-800">
                        Kata Sandi Saat Ini
                    </Label>
                    <PasswordInput
                        id="current_password"
                        name="current_password"
                        class="h-9 sm:h-10 text-xs sm:text-sm bg-white border-stone-200"
                        autocomplete="current-password"
                        placeholder="Kata sandi saat ini"
                    />
                    <InputError :message="errors.current_password" />
                </div>

                <div class="grid gap-1.5">
                    <Label for="password" class="text-xs sm:text-sm font-semibold text-stone-800">
                        Kata Sandi Baru
                    </Label>
                    <PasswordInput
                        id="password"
                        name="password"
                        class="h-9 sm:h-10 text-xs sm:text-sm bg-white border-stone-200"
                        autocomplete="new-password"
                        placeholder="Kata sandi baru"
                        :passwordrules="props.passwordRules"
                    />
                    <InputError :message="errors.password" />
                </div>

                <div class="grid gap-1.5">
                    <Label for="password_confirmation" class="text-xs sm:text-sm font-semibold text-stone-800">
                        Konfirmasi Kata Sandi Baru
                    </Label>
                    <PasswordInput
                        id="password_confirmation"
                        name="password_confirmation"
                        class="h-9 sm:h-10 text-xs sm:text-sm bg-white border-stone-200"
                        autocomplete="new-password"
                        placeholder="Konfirmasi kata sandi baru"
                        :passwordrules="props.passwordRules"
                    />
                    <InputError :message="errors.password_confirmation" />
                </div>

                <div class="flex items-center gap-4 pt-1">
                    <Button
                        type="submit"
                        :disabled="processing"
                        class="bg-[#853953] hover:bg-[#6c2e43] text-white font-semibold text-xs sm:text-sm h-9 sm:h-10 px-5 rounded-md shadow-xs cursor-pointer"
                        data-test="update-password-button"
                    >
                        {{ hasPassword ? 'Perbarui Kata Sandi' : 'Buat Kata Sandi' }}
                    </Button>
                </div>
            </Form>
        </div>

        <div class="rounded-xl bg-white border border-stone-200/80 p-4 sm:p-5 shadow-2xs">
            <DeleteUser />
        </div>
    </div>
</template>
