# Payment System Implementation TODO (Updated Flow)

## Overview
Customer: Form → Pilih metode → Upload bukti → Waiting.
Admin: Review bukti → Approve → Confirmed.

**Status:** Ready Step 1

## Steps

### [x] Step 0: Created TODO.md
### [x] Step 1: Update Booking Form ✅
- Added payment_method to form.blade.php
- Updated Pesanan $fillable
- Created BookingRequest.php
- Refactored prosesBooking to use BookingRequest, save payment_method, status='pending_payment'

### [x] Step 2: Konfirmasi + Upload ✅
- Added payment_method display, upload form in konfirmasi.blade.php
- Added CustomerController@uploadBukti using UploadBuktiRequest, save to storage/public/pembayaran, status='waiting_verification'
- Added route POST customer.booking.upload-bukti
- Fixed konfirmasiBooKing → konfirmasiBooking

### [ ] Step 3: Admin Side
- Edit admin/pesanan/detail.blade.php: Bukti preview.
- Admin/PesananController@verifyPayment: Status = 'confirmed'.

### [ ] Step 4: Polish
- Migration add payment_method if missing.
- FormRequest, notifications, tests.

## Commands
```
php artisan storage:link  (DONE)
php artisan migrate (if new col)
```

**Payment flow lengkap! Test dengan `php artisan serve`.**


### [ ] Step 3: Admin Side
- Edit admin/pesanan/detail.blade.php: Bukti preview.
- Admin/PesananController@verifyPayment: Status = 'confirmed'.

### [ ] Step 4: Polish
- Migration add payment_method if missing.
- FormRequest, notifications, tests.

## Commands
```
php artisan storage:link
php artisan migrate (if new col)
```

**Next: Implement Step 1 after confirm.**
