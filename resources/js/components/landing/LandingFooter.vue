<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import { Clock, Mail } from '@lucide/vue';
import AppLogo from '@/components/AppLogo.vue';
import { login, register } from '@/routes';

const emit = defineEmits<{
    scrollTo: [sectionId: string, event: Event];
}>();
</script>

<template>
    <footer class="site-footer">
        <div class="container footer-content-wrap">
            <div class="footer-grid">
                <div class="footer-brand-wrap">
                    <a href="#" class="brand footer-brand group" @click="emit('scrollTo', 'layanan', $event)">
                        <AppLogo layout="horizontal" variant="white" size="lg" />
                    </a>

                    <p class="footer-desc">
                        Platform agregator logistik berbasis PWA untuk UMKM dan toko online Indonesia. Bandingkan ongkir 8 ekspedisi resmi, cetak label thermal A6, dan pantau status pengiriman dalam satu pintu.
                    </p>

                    <div class="footer-address-card">
                        <div class="footer-contacts">
                            <div class="footer-contact-item">
                                <Mail class="icon-tiny text-[#c98da4]" />
                                <span>Email Dukungan: <strong>halo@satukirim.id</strong></span>
                            </div>
                            <div class="footer-contact-item">
                                <Clock class="icon-tiny text-[#c98da4]" />
                                <span>Jadwal Pickup Kurir: <strong>Senin – Minggu, 08:00 – 21:00 WIB</strong></span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="footer-nav-columns">
                    <div class="footer-col">
                        <h3 class="footer-col-title">Navigasi</h3>
                        <ul class="footer-col-links">
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">Cek Ongkir &amp; Riwayat Pengiriman</a></li>
                            <li><a href="#cara-kerja" @click="emit('scrollTo', 'cara-kerja', $event)">Cara Kerja</a></li>
                            <li><a href="#perbandingan" @click="emit('scrollTo', 'perbandingan', $event)">Keunggulan</a></li>
                            <li><a href="#fitur" @click="emit('scrollTo', 'fitur', $event)">Fitur Lengkap</a></li>
                            <li><a href="#faq" @click="emit('scrollTo', 'faq', $event)">Pertanyaan Populer (FAQ)</a></li>
                        </ul>
                    </div>

                    <div class="footer-col">
                        <h3 class="footer-col-title">Ekspedisi Mitra</h3>
                        <ul class="footer-col-links">
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">JNE Express &amp; J&amp;T Express</a></li>
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">SiCepat Ekspres &amp; AnterAja</a></li>
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">Ninja Xpress &amp; Lion Parcel</a></li>
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">POS Indonesia &amp; TIKI</a></li>
                        </ul>
                    </div>

                    <div class="footer-col">
                        <h3 class="footer-col-title">Mulai Menggunakan</h3>
                        <ul class="footer-col-links">
                            <li><Link :href="register()">Daftar Akun Gratis</Link></li>
                            <li><Link :href="login()">Masuk ke Dashboard</Link></li>
                            <li><a href="#layanan" @click="emit('scrollTo', 'layanan', $event)">Cek Tarif Ongkir Publik</a></li>
                            <li><a href="#testimoni" @click="emit('scrollTo', 'testimoni', $event)">Cerita UMKM</a></li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="footer-bottom-bar">
                <p class="copyright-text">
                    © {{ new Date().getFullYear() }} <strong>SatuKirim</strong> — Platform Agregator Pengiriman Paket Berbasis PWA untuk UMKM Indonesia.
                </p>
            </div>
        </div>
    </footer>
</template>
