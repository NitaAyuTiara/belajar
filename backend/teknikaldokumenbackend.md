1. Arsitektur TeknisFramework: NestJS (TypeScript)Database: Supabase (PostgreSQL)Validation: Zod (untuk skema request/response)Authentication: Google OAuth (via Supabase Auth)Storage: Supabase Storage (untuk foto bukti)2. Definisi Endpoint APIA. Modul Otentikasi (/auth)Backend akan mengandalkan Supabase Auth untuk menangani beban Google OAuth, namun NestJS dapat menyediakan endpoint untuk sinkronisasi profil pengguna.MethodEndpointDeskripsiValidasi (Zod)GET/auth/googleInisiasi Google Login-POST/auth/syncSinkronisasi data user dari Supabase Auth ke tabel profilesUserSchemaGET/auth/meMengambil data profil user yang sedang login-B. Modul Pengaduan (/complaints)Modul ini menangani alur laporan masyarakat dari pembuatan hingga penyelesaian.MethodEndpointDeskripsiRoleValidasi (Zod)POST/complaintsMengirim laporan pengaduan baruUserCreateComplaintSchemaGET/complaintsMengambil daftar laporan milik user sendiriUser-GET/complaints/allMengambil seluruh laporan (admin view)AdminPaginationSchemaGET/complaints/:idDetail laporan beserta tanggapan adminAll-PATCH/complaints/:id/statusUpdate status (Pending/Proses/Selesai)AdminUpdateStatusSchemaPOST/complaints/:id/responseMemberikan tanggapan/jawaban laporanAdminResponseSchemaC. Modul Admin & Statistik (/admin)Digunakan untuk pemantauan sistem secara menyeluruh.MethodEndpointDeskripsiRoleGET/admin/usersDaftar semua pengguna terdaftarAdminGET/admin/statsStatistik jumlah laporan berdasarkan kategori/statusAdmin3. Skema Validasi ZodBerikut adalah contoh implementasi skema validasi untuk memastikan integritas data.TypeScriptimport { z } from 'zod';

// Skema untuk membuat laporan baru
export const CreateComplaintSchema = z.object({
title: z.string().min(10).max(100),
description: z.string().min(20),
category: z.enum(['infrastruktur', 'keamanan', 'pelayanan', 'lainnya']),
image_url: z.string().url(), // Diambil setelah upload ke Supabase Storage
});

// Skema untuk update status oleh Admin
export const UpdateStatusSchema = z.object({
status: z.enum(['pending', 'proses', 'selesai']),
admin_response: z.string().optional(),
}); 4. Alur Integrasi Google OAuthBackend NestJS akan berfungsi sebagai jembatan validasi token:Frontend memicu Google Login melalui Supabase SDK.Supabase mengembalikan access_token dan user_data.Frontend mengirimkan token tersebut ke Backend NestJS melalui Header (Bearer Token).NestJS (Guard) memvalidasi token tersebut ke Supabase Auth API untuk memastikan identitas user dan mengecek role dari tabel profiles.5. Struktur Folder Backend (Saran)Plaintextsrc/
├── auth/ # Google OAuth logic & JWT/Supabase Guards
├── complaints/ # Controller & Service pengaduan
├── profiles/ # Manajemen data user (Admin only)
├── common/ # Zod schemas & Exception filters
└── supabase/ # Supabase Client provider
