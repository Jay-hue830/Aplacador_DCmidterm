<script setup>  
import { ref } from 'vue';
const props = defineProps({
  enrollmentData: {
    type: Object,
    required: true
  }
});
const enrollmentData = ref(props.enrollmentData);


</script>

<template>
  <div class="enrollment-display">
    <h2>Enrollment Display</h2>
    <p><strong>Name:</strong> {{ enrollmentData.name }}</p>
    <p><strong>Student ID:</strong> {{ enrollmentData.id }}</p>
    <p><strong>Email:</strong> {{ enrollmentData.email }}</p>
    <p><strong>Course:</strong> {{ enrollmentData.course }}</p>
    <p><strong>Year Level:</strong> {{ enrollmentData.yearLevel }}</p>
    <p><strong>Enrollment Confirmation:</strong> {{ enrollmentData.enrollmentConfirmation ? 'Yes' : 'No' }}</p>
    <p><strong>Reason for Enrollment:</strong> {{ enrollmentData.reasonForEnrollment }}</p>
  </div>
</template>     


