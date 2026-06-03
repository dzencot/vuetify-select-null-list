<template>
  <v-card>
    <v-card-title>Team Members</v-card-title>
    <v-card-text>
      <v-table>
        <thead>
          <tr>
            <th>Name</th>
            <th>Role</th>
            <th>Experience</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="member in team" :key="member.name">
            <td>{{ member.name }}</td>
            <td>{{ member.role }}</td>
            <td>{{ member.experience }} years</td>
          </tr>
        </tbody>
      </v-table>
    </v-card-text>
  </v-card>
</template>

<script setup>
const team = [
  { name: 'Alice', role: 'Frontend Developer', experience: 5 },
  { name: 'Bob', role: 'Backend Developer', experience: 7 },
  { name: 'Charlie', role: 'Designer', experience: 4 },
  { name: 'Diana', role: 'Project Manager', experience: 8 },
]
</script>
