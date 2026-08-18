<script setup>
import EnrollmentForm from './components/EnrollmentForm.vue'
import EnrollmentDisplay from './components/EnrollmentDisplay.vue'
</script>

<template>
  <EnrollmentForm />
  <EnrollmentDisplay :enrollmentData="{ name: 'Jaycel Aplacador', 
  id: '123456', 
  email: 'jaycel.aplacador@example.com', 
  course: 'BSIT', 
  yearLevel: '3rd Year', 
  enrollmentConfirmation: true, 
  reasonForEnrollment: 'I want to pursue a career in software developer.' }" />
</template>
