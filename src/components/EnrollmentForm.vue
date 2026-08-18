<script setup>
import { ref } from 'vue';

const studentName = ref('');
const studentId = ref('');
const studentEmail = ref('');
const studentCourse = ref('');
const studentYearLevel = ref('');
const ReasonForEnrollment = ref('');
const EnrollmentConfirmation = ref(false);  
const EnrollmentForm = ref({
  name: '',
  id: '',
  email: '',
  course: '',
  yearLevel: '',
  enrollmentConfirmation: false,
  reasonForEnrollment: ''

});
</script>

<template>
    <div class="enrollment-form">
        <h2>Enrollment Form</h2>
        <form @submit.prevent="submitForm">
        <div class="form-group">
            <label for="name">Name:</label>
            <input type="text" id="name" v-model="EnrollmentForm.name" required />
        </div>
        <div class="form-group">
            <label for="id">Student ID:</label>
            <input type="text" id="id" v-model="EnrollmentForm.id" required />
        </div>
        <div class="form-group">
            <label for="email">Email:</label>
            <input type="email" id="email" v-model="EnrollmentForm.email" required />
        </div>
        <div class="form-group">
            <label for="course">Course:</label>
            <input type="text" id="course" v-model="EnrollmentForm.course" required />
        </div>
        <div class="form-group">
            <label for="yearLevel">Year Level:</label>
            <input type="text" id="yearLevel" v-model="EnrollmentForm.yearLevel" required />
        </div>
        <div class="form-group">
            <label for="enrollmentConfirmation">Enrollment Confirmation:</label>
            <input type="checkbox" id="enrollmentConfirmation" v-model="EnrollmentForm.enrollmentConfirmation" />
        </div>
        <div class="form-group">
            <label for="reasonForEnrollment">Reason for Enrollment:</label>
            <textarea id="reasonForEnrollment" v-model="EnrollmentForm.reasonForEnrollment" required></textarea>
        </div>
        <button type="submit">Submit</button>
        </form>
    </div>
</template>