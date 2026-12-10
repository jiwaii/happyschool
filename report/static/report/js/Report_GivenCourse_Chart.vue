<template>
    <Bar
        id="my-chart-id"
        :options="chartOptions"
        :data="chartData"
    />
    {{ notes }}
</template>

<script>
import { Bar } from "vue-chartjs";
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from "chart.js";

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale);

export default {
    name: "BarChart",
    components: { Bar },
    props: {
        notes: {
            type: String,
            required: true,
        },
    },
    data() {
        return {
            cotname: ["bo", "zo"],
            chartData: {
                labels: ["bo", "zo"],
                datasets: [{ data: [10, 50] }],
            },
            chartOptions: {
                responsive: true,
            },
        };
    },
};
</script>
