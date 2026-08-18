<script setup>
import {ref} from 'vue';

const StudentName = ref('')
const StudentId = ref('')
const Email = ref('')
const Course = ref('')
const YearLevel = ref('')
const Agreement = ref('')
const StudentInformation= ref('')


</script>

<template>
    <form @submit.prevent="Hello">
        <h2>Student Form</h2>
        <input v-model="StudentName" type="text" placeholder="Enter StudentName"/>
        <br>
        <input v-model="StudentId" type="number" placeholder="Enter your ID"/>
        <br>
        <input v-model="Email" type="text" placeholder="exam@gmail.com"/>
        <br>
        <select required>
            <option value="default">Select your course</option>
            <option value="course">BSIT</option>
            <option value="course">BSIS</option>
            <option value="course">BSCS</option>
        </select>
        <br>
        <input v-model="YearLevel" type="radio" value="1st"/> 1st year <br>
     <input v-model="YearLevel" type="radio" value="2st"/> 2st year <br>
      <input v-model="YearLevel" type="radio" value="3st"/> 3st year <br>
       <input v-model="YearLevel" type="radio" value="4st"/> 4st year <br>
        <input v-model="Agreement" type="checkbox"/> Agreement <br>
        <input v-model="Information" type="textarea" placeholder="Enter your Information"/>   
        <br>   
        <button type="submit">submit</button> 

        
    </form>
            <h4>Name: {{name}}</h4>
            <h4>Id: {{number}}</h4>
            <h4>Email: {{Email}}</h4>
            <h4>Course: {{Course}}</h4>
            <h4>Yearlevel: {{}}</h4>
            <h4>Information: {{Information}}</h4>
            <h4>Agreement: {{Agreement}}</h4>
        
          
          
</template>